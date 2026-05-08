# Flink Aggregation Job

## Objective

The Flink aggregation job processes financial transaction events in real time using Apache Flink and Apache Kafka.

This module covers requirement R2.3:

> Create a Flink job that consumes Kafka events, applies a 1-minute tumbling window, and calculates aggregations such as count, average, and maximum.

## Related Files

```text
flink/
├── Dockerfile
└── aggregation.sql
```

## Dockerfile

The `flink/Dockerfile` builds a custom Flink image and adds the Kafka SQL connector required by Flink to consume and publish Kafka messages.

```dockerfile
FROM flink:1.18.1-scala_2.12-java17

RUN curl -L -o /opt/flink/lib/flink-sql-connector-kafka-3.1.0-1.18.jar \
    https://repo1.maven.org/maven2/org/apache/flink/flink-sql-connector-kafka/3.1.0-1.18/flink-sql-connector-kafka-3.1.0-1.18.jar
```

## Input Topics

The job consumes events from:

- `transactions-online`
- `transactions-pos`

The source table uses a topic pattern:

```sql
'topic-pattern' = 'transactions-(online|pos)'
```

This allows Flink to consume both transaction sources using a single source table.

## Output Topic

The job publishes aggregated results to:

```text
transactions-aggregated
```

## Input Fields

The job expects events with the following fields:

| Field | Type |
|---|---|
| `transaction_id` | STRING |
| `card_id` | STRING |
| `event_timestamp` | STRING |
| `produced_at` | STRING |
| `channel` | STRING |
| `amount` | DOUBLE |
| `currency` | STRING |
| `status` | STRING |
| `merchant_name` | STRING |
| `merchant_category` | STRING |
| `city` | STRING |
| `country` | STRING |

## Timestamp Handling

The producers generate timestamps in ISO format with microsecond precision, for example:

```text
2026-05-08T14:15:00.123456+00:00
```

Flink watermarks require timestamp precision from 0 to 3, so the job converts the string timestamp into a computed field called `event_time`:

```sql
event_time AS CAST(
    REPLACE(SUBSTRING(event_timestamp, 1, 23), 'T', ' ')
    AS TIMESTAMP(3)
)
```

The watermark is then defined as:

```sql
WATERMARK FOR event_time AS event_time - INTERVAL '5' SECOND
```

This allows Flink to process events using event time and tolerate a small delay of 5 seconds.

## Windowing Logic

The job applies a 1-minute tumbling window:

```sql
TUMBLE(TABLE transactions, DESCRIPTOR(event_time), INTERVAL '1' MINUTE)
```

A tumbling window groups events into fixed, non-overlapping time intervals.

## Grouping Criteria

The aggregation groups events by:

- `window_start`
- `window_end`
- `channel`
- `currency`
- `merchant_category`

The job does not group by `city`, because grouping by city creates excessive fragmentation and many output rows with very low transaction counts.

Instead, the job calculates:

```sql
COUNT(DISTINCT city) AS distinct_city_count
```

This keeps the aggregation more useful for dashboards while still preserving geographic diversity as a metric.

## Aggregated Metrics

| Metric | Description |
|---|---|
| `transaction_count` | Total number of transactions in the window |
| `approved_count` | Number of approved transactions |
| `rejected_count` | Number of rejected transactions |
| `pending_count` | Number of pending transactions |
| `distinct_city_count` | Number of distinct cities in the window |
| `distinct_card_count` | Number of distinct cards in the window |
| `avg_amount` | Average transaction amount |
| `min_amount` | Minimum transaction amount |
| `max_amount` | Maximum transaction amount |
| `total_amount` | Sum of transaction amounts |

## Justification for Grouping by `merchant_category`

The original project plan considered grouping by merchant or card. However, grouping by individual merchant or individual card can generate too many combinations and fragment the output.

The job groups by `merchant_category` because it is more useful for dashboard-level analysis. It allows the system to compare transaction behavior across business sectors such as:

- groceries
- restaurants
- fuel
- electronics
- clothing
- travel
- entertainment
- health

This approach keeps the results readable and useful for visual analytics.

## Output Example

```json
{
  "window_start": "2026-05-08 19:15:00.000",
  "window_end": "2026-05-08 19:16:00.000",
  "channel": "ONLINE",
  "currency": "COP",
  "merchant_category": "clothing",
  "transaction_count": 343,
  "approved_count": 275,
  "rejected_count": 62,
  "pending_count": 6,
  "distinct_city_count": 295,
  "distinct_card_count": 163,
  "avg_amount": 299.30,
  "min_amount": 6.19,
  "max_amount": 18879.84,
  "total_amount": 102660.90
}
```

## Automatic Execution

The aggregation job is submitted automatically through Docker Compose using the service:

```text
flink-aggregation-job
```

When the stack starts, this service waits for Kafka and Flink to be ready, then runs the SQL file automatically.

## Validation Command

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-aggregated --from-beginning --max-messages 10
```

If JSON messages appear in `transactions-aggregated`, the job is working correctly.