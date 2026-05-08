# Producers

## Objective

The producer module generates simulated financial transaction events and sends them to Kafka.

The project includes two producers:

| File | Topic | Channel |
|---|---|---|
| `producers/producer_online.py` | `transactions-online` | ONLINE |
| `producers/producer_pos.py` | `transactions-pos` | POS |

## Run ONLINE Producer

```bash
python producers\producer_online.py --rate 60
```

## Run POS Producer

```bash
python producers\producer_pos.py --rate 60
```

## Throughput

Each producer is configured to generate events continuously.

Using:

```bash
--rate 60
```

for both producers helps ensure the combined throughput is above 100 events per second.

Expected approximate rate:

| Producer | Expected Real Rate |
|---|---:|
| ONLINE | ~55–58 events/sec |
| POS | ~55–58 events/sec |
| Combined | >100 events/sec |

## Event Generator

The producers use:

```text
producers/schema.py
```

This file defines:

- Transaction event structure
- Allowed channels
- Allowed statuses
- Allowed currencies
- Merchant categories
- Card pool
- Synthetic anomaly injection
- Invalid messages for DLQ testing

## Generated Event Types

The generator can produce:

- Normal transactions
- High amount transactions
- Same-card bursts
- Rejected transactions
- Pending transactions
- Invalid messages for DLQ testing

## Kafka Message Key

The Kafka key used by the producers is:

```text
card_id
```

This is important because it keeps transactions from the same card in the same Kafka partition.

## Example Event

```json
{
  "transaction_id": "550e8400-e29b-41d4-a716-446655440000",
  "card_id": "4532015112830366",
  "event_timestamp": "2026-01-15T14:30:22.123456+00:00",
  "produced_at": "2026-01-15T14:30:22.124001+00:00",
  "channel": "ONLINE",
  "amount": 142.50,
  "currency": "COP",
  "status": "APPROVED",
  "merchant_name": "Tienda Andina S.A.S.",
  "merchant_category": "groceries",
  "city": "Bogota",
  "country": "CO"
}
```

## Notes

Temporary Kafka warnings may appear during execution, such as:

```text
NotLeaderForPartitionError
KafkaConnectionError
socket disconnected
```

If the producer continues sending events and the real rate remains stable, the producer is still working.