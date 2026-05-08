# Flink Anomaly Detection Jobs

## Objective

The anomaly detection jobs identify suspicious financial transaction patterns in real time.

This module covers requirement R2.4:

> Implement a second Flink job that detects anomalies in real time and emits alerts to a separate Kafka topic.

## Output Topic

Detected anomalies are published to:

```text
alerts
```

## Types of Anomalies

The system detects at least three types of anomalies:

| Alert Type | Description |
|---|---|
| High amount | Transaction amount is unusually high |
| Burst | A card generates many transactions in a short time |
| Declined pattern | Three rejected transactions followed by one approved transaction |

## Expected Alert Structure

```json
{
  "alert_id": "uuid",
  "card_id": "4532015112830366",
  "alert_type": "HIGH_AMOUNT",
  "severity": "high",
  "triggered_at": "2026-01-15T14:30:25Z",
  "source_transaction_ids": ["uuid1", "uuid2"],
  "details": {
    "amount": 50000
  }
}
```

## Importance of Kafka Key

The producers use `card_id` as the Kafka message key.

This is important because it keeps all events from the same card in the same Kafka partition, preserving order for stateful detection patterns.

## Validation

To consume alerts:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic alerts --from-beginning --max-messages 10
```

If alert JSON messages appear, the anomaly detection job is working correctly.