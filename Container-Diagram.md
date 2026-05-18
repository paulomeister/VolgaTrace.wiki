# Container Diagram

## Overview

The following diagram represents the complete distributed architecture of the VolgaTrace real-time financial transaction processing system.

The architecture is based on:

- Apache Kafka
- Apache Flink
- Elasticsearch
- Kibana
- Kafka Connect
- Python producers
- Docker Compose orchestration

## Diagram

![VolgaTrace Architecture](../Diagrama-arquitectura-volgatrace.png)

## Main Flow

```text
Python Producers
    ↓
Kafka Topics
    ↓
Flink Jobs
    ↓
Kafka Output Topics
    ↓
Kafka Connect
    ↓
Elasticsearch
    ↓
Kibana Dashboards
```

## Components

### ONLINE Producer

Generates simulated e-commerce transactions.

Publishes events to:

```text
transactions-online
```

Expected throughput:

```text
~50 events/sec
```

---

### POS Producer

Generates simulated physical POS transactions.

Publishes events to:

```text
transactions-pos
```

Expected throughput:

```text
~50 events/sec
```

---

### Apache Kafka

Acts as the distributed messaging backbone of the system.

Responsibilities:

- Topic persistence
- Event buffering
- Producer/consumer decoupling
- Partition management
- Retention policies

Topics:

| Topic | Purpose |
|---|---|
| transactions-online | ONLINE transactions |
| transactions-pos | POS transactions |
| transactions-aggregated | Aggregation outputs |
| alerts | Anomaly alerts |
| transactions-dlq | Invalid messages |

---

### Flink Jobs

Apache Flink performs real-time stream processing.

Jobs include:

- Aggregation job
- Anomaly detection job

Responsibilities:

- Tumbling windows
- Stateful processing
- Real-time alerts
- DLQ handling
- Kafka consumption and production

---

### Elasticsearch

Stores processed streaming results for analytical querying and dashboard visualization.

Responsibilities:

- Store transactions
- Store aggregations
- Store alerts
- Enable filtering and aggregations

---

### Kibana

Visualization layer of the system.

Responsibilities:

- Dashboards
- Real-time charts
- Metrics visualization
- Alert visualization
- Heatmaps and histograms