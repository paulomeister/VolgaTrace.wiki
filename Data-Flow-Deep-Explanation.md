# Data Flow Deep Explanation

## 1. Event Generation

Python producers generate synthetic transactions.

Each event includes:

- transaction_id
- card_id
- amount
- status
- timestamps

---

## 2. Kafka Ingestion

Kafka stores raw events in:

- transactions-online
- transactions-pos

Kafka guarantees:

- ordering per partition (card_id key)
- durability
- replay capability

---

## 3. Stream Processing (Flink)

Flink consumes Kafka topics and performs:

### Aggregation Job

- 1-minute tumbling window
- grouping by:
  - channel
  - currency
  - merchant_category
- computes:
  - count
  - avg
  - min/max
  - distinct values

---

### Anomaly Detection Job

Detects:

- high amount transactions
- burst patterns (same card)
- fraud-like sequences

Outputs:

- alerts topic

---

## 4. Kafka Connect Layer

Kafka Connect automatically:

- reads Kafka topics
- transforms JSON
- writes to Elasticsearch

No code required.

---

## 5. Elasticsearch Layer

Stores:

- aggregated metrics
- alerts
- raw enriched events

Supports:

- filtering
- aggregation
- dashboards

---

## 6. Kibana Layer

Visualizes:

- time series
- histograms
- heatmaps
- live counters
- alerts dashboard

---

## End-to-End Flow

```text
Producers → Kafka → Flink → Kafka → Connect → Elasticsearch → Kibana
```