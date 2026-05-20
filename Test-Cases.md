# Test Cases

## Objective

This page defines and organizes the test cases used to validate the VolgaTrace real-time transaction processing pipeline.

The tests are grouped into three main blocks:

1. Functional tests
2. Error handling tests
3. Performance tests

These tests validate that the system receives events, processes data, emits results to the correct Kafka topics, handles invalid messages, maintains acceptable throughput and latency, and preserves pipeline stability under sustained load.

---

# Test Blocks

| Block                | Purpose                                                 | Test Cases     | General Idea                                                                                                                                   |
| -------------------- | ------------------------------------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Functional tests     | Validate expected behavior with correct data            | CP-01 to CP-06 | Confirm that producers publish events, Flink generates aggregations, and anomaly rules emit alerts                                             |
| Error handling tests | Validate resilience against invalid data                | CP-07 to CP-08 | Confirm that invalid messages are isolated in the DLQ without stopping the pipeline                                                            |
| Performance tests    | Validate throughput, latency, persistence and stability | CP-09 to CP-12 | Measure minimum throughput, end-to-end latency, incremental load capacity, sustained load, Elasticsearch persistence, and Kibana visualization |

---

# 1. Functional Tests

Functional tests validate the expected behavior of the system when it receives valid data.

The goal is to confirm that:

* Input sources publish observable messages.
* Aggregation jobs produce outputs in the correct topic.
* Business rules generate alerts when anomalous patterns appear.

---

## CP-01 — Valid ONLINE Event Production

| Field               | Description                                                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Objective           | Verify that the ONLINE producer publishes messages to `transactions-online` using the project data contract                                                              |
| Preconditions       | Docker Compose stack is running, Kafka is operational, `transactions-online` exists, ONLINE producer is available                                                        |
| Input / Stimulus    | Execute the ONLINE producer                                                                                                                                              |
| Procedure           | 1. Run the ONLINE producer. 2. Open Kafka UI. 3. Inspect `transactions-online`. 4. Verify incoming messages. 5. Inspect sample messages and validate the expected schema |
| Expected Result     | Messages are published to `transactions-online`; most messages contain the required fields; a controlled small proportion of invalid messages may exist                  |
| Acceptance Criteria | The test passes if the producer publishes messages to the correct topic and most observed messages follow the expected data contract                                     |

### Command

```bash
python producers\producer_online.py --rate 60
```

### Validation

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-online --from-beginning --max-messages 5
```

---

## CP-02 — Valid POS Event Production

| Field               | Description                                                                                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Objective           | Verify that the POS producer publishes messages to `transactions-pos` using the project data contract                                                              |
| Preconditions       | Stack is running, `transactions-pos` exists, POS producer is available                                                                                             |
| Input / Stimulus    | Execute the POS producer                                                                                                                                           |
| Procedure           | 1. Run the POS producer. 2. Open Kafka UI. 3. Inspect `transactions-pos`. 4. Verify incoming messages. 5. Inspect sample messages and validate the expected schema |
| Expected Result     | Messages are published to `transactions-pos`; most messages contain the required fields; controlled invalid messages may exist                                     |
| Acceptance Criteria | The test passes if the POS producer publishes messages to the correct topic and most messages follow the expected contract                                         |

### Command

```bash
python producers\producer_pos.py --rate 60
```

### Validation

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-pos --from-beginning --max-messages 5
```

---

## CP-03 — Functional Validation of Aggregated Output

| Field               | Description                                                                                                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Objective           | Verify that the aggregation job produces results in `transactions-aggregated` using a 1-minute tumbling window                                                                                                           |
| Preconditions       | Stack is running, aggregation job is deployed, `transactions-aggregated` exists, producers are available                                                                                                                 |
| Input / Stimulus    | Run both producers long enough to complete at least one aggregation window                                                                                                                                               |
| Procedure           | 1. Run ONLINE and POS producers. 2. Keep the event flow active for at least one minute. 3. Open Kafka UI or use the console consumer. 4. Inspect `transactions-aggregated`. 5. Confirm aggregated messages are generated |
| Expected Result     | Aggregated messages are published to `transactions-aggregated`; output reflects processed input events; window behavior is consistent with a 1-minute tumbling window                                                    |
| Acceptance Criteria | The test passes if aggregated output appears in the correct topic and contains coherent calculated metrics                                                                                                               |

### Commands

```bash
python producers\producer_online.py --rate 60
```

```bash
python producers\producer_pos.py --rate 60
```

### Validation

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-aggregated --from-beginning --max-messages 10
```

### Expected Output Example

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

---

## CP-04 — High Amount Alert Validation

| Field               | Description                                                                                                                                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Verify that a valid transaction with an unusually high amount generates an alert in `alerts`                                                                                                                              |
| Preconditions       | Anomaly detection job is running, `alerts` topic exists, controlled transaction publishing is possible                                                                                                                    |
| Input / Stimulus    | Publish a valid transaction with an amount high enough to trigger the current high amount rule                                                                                                                            |
| Procedure           | 1. Publish a controlled transaction to `transactions-online` or `transactions-pos`. 2. Use an amount that guarantees detection. 3. Wait for Flink processing. 4. Inspect `alerts`. 5. Confirm that an alert was generated |
| Expected Result     | A high amount alert is published to `alerts`; the alert is traceable by `card_id` and `source_transaction_id`                                                                                                             |
| Acceptance Criteria | The test passes if the controlled transaction produces a traceable alert in `alerts`                                                                                                                                      |

### Validation

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic alerts --from-beginning --max-messages 10
```

---

## CP-05 — High Frequency / Burst Alert Validation

| Field               | Description                                                                                                                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Verify that more than 5 valid transactions from the same `card_id` within a short time window generate a burst alert                                                                         |
| Preconditions       | Anomaly detection job is active, `alerts` topic exists, multiple controlled events can be sent for the same card                                                                             |
| Input / Stimulus    | Send more than 5 valid transactions with the same `card_id` in a short interval                                                                                                              |
| Procedure           | 1. Send more than 5 transactions for the same `card_id`. 2. Ensure they occur within the required time window. 3. Wait for Flink processing. 4. Inspect `alerts`. 5. Confirm the burst alert |
| Expected Result     | A `BURST` alert is generated in `alerts`                                                                                                                                                     |
| Acceptance Criteria | The test passes if the burst pattern produces a traceable alert for the selected `card_id`                                                                                                   |

### Validation

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic alerts --from-beginning --max-messages 10
```

---

## CP-06 — Brute Force / Declined Pattern Alert Validation

| Field               | Description                                                                                                                                                                             |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Verify that three consecutive `REJECTED` transactions followed by one `APPROVED` transaction for the same card generate an alert                                                        |
| Preconditions       | Anomaly detection job is active, `alerts` topic exists, controlled sequence publishing is possible                                                                                      |
| Input / Stimulus    | Sequence for the same `card_id`: `REJECTED`, `REJECTED`, `REJECTED`, `APPROVED`                                                                                                         |
| Procedure           | 1. Publish the sequence in the defined order. 2. Ensure the sequence occurs within the configured time window. 3. Wait for Flink processing. 4. Inspect `alerts`. 5. Validate the alert |
| Expected Result     | A `DECLINED_PATTERN` alert is generated in `alerts`                                                                                                                                     |
| Acceptance Criteria | The test passes if the complete sequence is detected and an alert is emitted                                                                                                            |

### Validation

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic alerts --from-beginning --max-messages 10
```

---

# 2. Error Handling Tests

Error handling tests verify that invalid input data does not compromise the general operation of the pipeline.

The goal is to confirm that:

* Invalid messages are isolated in the DLQ.
* Valid messages continue to be processed after errors.
* The pipeline does not stop when malformed messages appear.

---

## CP-07 — Invalid Messages Sent to DLQ

| Field               | Description                                                                                                                                                                      |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Verify that invalid messages consumed by the anomaly job are redirected to `transactions-dlq`                                                                                    |
| Preconditions       | Anomaly job is active, `transactions-dlq` exists, invalid messages can be sent to input topics                                                                                   |
| Input / Stimulus    | Messages with missing fields, invalid types, invalid timestamps, empty messages, or malformed JSON                                                                               |
| Procedure           | 1. Send invalid messages to `transactions-online` or `transactions-pos`. 2. Observe the job behavior. 3. Inspect `transactions-dlq`. 4. Confirm invalid messages were redirected |
| Expected Result     | Invalid messages are not processed as valid transactions; they are sent to `transactions-dlq`; the job continues running                                                         |
| Acceptance Criteria | The test passes if invalid messages end in DLQ and do not interrupt valid processing                                                                                             |

### Validation

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-dlq --from-beginning --max-messages 10
```

---

## CP-08 — Pipeline Continuity After Errors

| Field               | Description                                                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Verify that after receiving invalid messages, the system continues processing valid messages correctly                                                  |
| Preconditions       | Anomaly job is active, `transactions-dlq` exists, mixed valid and invalid messages can be sent                                                          |
| Input / Stimulus    | A mixed sequence: valid messages, invalid messages, then valid messages again                                                                           |
| Procedure           | 1. Send valid messages. 2. Send invalid messages. 3. Send valid messages again. 4. Inspect DLQ and valid output topics. 5. Verify processing continuity |
| Expected Result     | Invalid messages go to `transactions-dlq`; valid messages continue to be processed normally; jobs do not stop                                           |
| Acceptance Criteria | The test passes if the pipeline isolates invalid messages and keeps processing later valid messages                                                     |

### Validation Commands

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-dlq --from-beginning --max-messages 10
```

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-aggregated --from-beginning --max-messages 10
```

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic alerts --from-beginning --max-messages 10
```

---

# 3. Performance Tests

Performance tests measure whether the system satisfies the performance requirements defined for the project.

The goal is to measure:

* Minimum sustained throughput
* End-to-end latency
* Maximum approximate sustained throughput
* Stability under sustained load
* Elasticsearch persistence
* Kibana visualization consistency

---

## CP-09 — Minimum Sustained Throughput

| Field               | Description                                                                                                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Verify that the system sustains a minimum combined throughput of 100 events per second between ONLINE and POS producers                                                                           |
| Preconditions       | Complete pipeline is running; Kafka and Kafka UI are active; ONLINE and POS producers are available; required Flink jobs are RUNNING; monitoring for sent and received events is available        |
| Input / Stimulus    | Sustained combined load of at least 100 events/sec                                                                                                                                                |
| Procedure           | 1. Configure ONLINE and POS producers to reach at least 100 events/sec combined. 2. Run the load for a defined interval. 3. Monitor pipeline stability. 4. Record sent and processed event counts |
| Expected Result     | The system remains stable; Kafka receives messages correctly; combined throughput reaches at least 100 events/sec; no critical failures appear                                                    |
| Acceptance Criteria | The test passes if the combined throughput is >=100 events/sec during the test interval without service interruptions and with numeric evidence of sent and processed events                      |

### Suggested Configuration

```bash
python producers\producer_online.py --rate 60 --duration 120
```

```bash
python producers\producer_pos.py --rate 60 --duration 120
```

### Expected Combined Rate

```text
ONLINE ~55–58 events/sec
POS    ~55–58 events/sec
TOTAL  >100 events/sec
```

---

## CP-10 — End-to-End Alert Latency

| Field               | Description                                                                                                                                                                                                                                                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Measure end-to-end latency from transaction production to alert generation in `alerts`, validating an average latency below 3 seconds                                                                                                                                                                                           |
| Preconditions       | Kafka, Kafka UI and Flink are active; Fraud Detection Job is RUNNING; `transactions-online` and `alerts` topics exist; events contain `produced_at`; alerts can be correlated by `source_transaction_id`                                                                                                                        |
| Input / Stimulus    | Controlled HIGH_AMOUNT transactions generating immediate alerts                                                                                                                                                                                                                                                                 |
| Procedure           | 1. Generate valid HIGH_AMOUNT events with unique `transaction_id`. 2. Publish them to `transactions-online`. 3. Consume generated alerts from `alerts`. 4. Correlate alerts using `source_transaction_id`. 5. Convert timestamps to epoch seconds. 6. Calculate latency for each event. 7. Compute min, max and average latency |
| Expected Result     | All alerts are generated correctly and average latency remains below 3000 ms                                                                                                                                                                                                                                                    |
| Acceptance Criteria | The test passes if alerts are correctly correlated and average end-to-end latency is below 3 seconds without critical failures                                                                                                                                                                                                  |

### Suggested Test Configuration

```text
Samples: 20 events
amount: 20000.00
currency: USD
status: APPROVED
transaction_id: cp10-latency-001 ... cp10-latency-020
```

### Latency Formula

```text
latency_ms = (triggered_at - produced_at_epoch) * 1000
```

### Important Note

`transactions-aggregated` is not suitable for sub-3-second latency measurement because it uses a 1-minute tumbling window.

Immediate outputs such as `alerts` should be used for real latency validation.

---

## CP-11 — Incremental Throughput

| Field               | Description                                                                                                                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Evaluate system behavior under progressive load increments and identify approximate sustained throughput capacity                                                                            |
| Preconditions       | Kafka, Kafka UI and Flink are active; required jobs are RUNNING; producers are configurable; monitoring and backpressure observation are available                                           |
| Input / Stimulus    | Progressive load levels using ONLINE and POS producers                                                                                                                                       |
| Procedure           | 1. Run the first load level. 2. Record sent events, real throughput and errors. 3. Observe Flink metrics and backpressure. 4. Increase load progressively. 5. Identify the degradation point |
| Expected Result     | The system sustained capacity and degradation point are identified and documented                                                                                                            |
| Acceptance Criteria | The test passes if the team obtains measurable evidence of maximum sustained throughput and system degradation behavior                                                                      |

### Suggested Load Levels

```text
Level 1 → 100 ONLINE + 100 POS = 200 ev/s
Level 2 → 150 ONLINE + 150 POS = 300 ev/s
Level 3 → 200 ONLINE + 200 POS = 400 ev/s
```

### Suggested Duration

```text
120 seconds per load level
```

### Throughput Formula

```text
throughput_real = total_sent_events / duration_seconds
```

---

## CP-12 — Sustained Load, Persistence and Visualization

| Field               | Description                                                                                                                                                                                                                                                                                   |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objective           | Verify that the system supports sustained load, persists processed data into Elasticsearch, and visualizes information correctly in Kibana                                                                                                                                                    |
| Preconditions       | Kafka, Kafka UI, Flink, Elasticsearch and Kibana are active; required jobs are RUNNING; Elasticsearch indexes and Kibana dashboards are configured                                                                                                                                            |
| Input / Stimulus    | Sustained load generating at least 10,000 events                                                                                                                                                                                                                                              |
| Procedure           | 1. Verify active services. 2. Register initial Kafka and Elasticsearch counts. 3. Run ONLINE and POS producers with sustained load. 4. Record logs and throughput. 5. Verify Flink job stability. 6. Validate persisted records in Elasticsearch. 7. Validate visualization updates in Kibana |
| Expected Result     | At least 10,000 events are generated and persisted successfully; the pipeline remains stable; Kibana visualizes updated information correctly                                                                                                                                                 |
| Acceptance Criteria | The test passes if the pipeline processes sustained load successfully, persists records into Elasticsearch, and Kibana displays the processed information correctly                                                                                                                           |

### Suggested Commands

```bash
python producers\producer_online.py --rate 100 --duration 120
```

```bash
python producers\producer_pos.py --rate 100 --duration 120
```

### Expected Volume

```text
transactions-online  ~12,000 events
transactions-pos     ~12,000 events
TOTAL                ~24,000 events
```

---

# Evidence to Capture

For the final report and presentation, capture evidence of:

1. `docker compose ps` showing active services
2. Kafka UI showing input and output topics
3. ONLINE producer running with stable real rate
4. POS producer running with stable real rate
5. Flink UI showing submitted jobs and processing metrics
6. `transactions-aggregated` output messages
7. `alerts` output messages
8. `transactions-dlq` messages when invalid data is tested
9. Throughput logs from producers
10. Latency calculation tables or CSV evidence
11. Elasticsearch persisted record counts
12. Kibana dashboards and visualizations
13. Backpressure or degradation evidence during incremental load testing
