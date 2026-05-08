# System Architecture

## Overview

VolgaTrace is designed as a real-time streaming pipeline for financial transaction processing.

The architecture follows a layered approach:

1. Event generation layer
2. Messaging layer
3. Stream processing layer
4. Persistence layer
5. Visualization layer

## Architecture Diagram

```text
+-----------------------+
| Python Producers      |
| ONLINE / POS          |
+----------+------------+
           |
           v
+-----------------------+
| Apache Kafka          |
| transactions-online   |
| transactions-pos      |
+----------+------------+
           |
           v
+-----------------------+
| Apache Flink          |
| Aggregation Job       |
| Anomaly Detection Job |
+----------+------------+
           |
           v
+-----------------------+
| Kafka Output Topics   |
| transactions-aggregated|
| alerts                |
| transactions-dlq      |
+----------+------------+
           |
           v
+-----------------------+
| Elasticsearch         |
+----------+------------+
           |
           v
+-----------------------+
| Kibana Dashboards     |
+-----------------------+
```

## Components

### Python Producers

The producers generate simulated financial transaction events.

There are two sources:

- ONLINE transactions
- POS transactions

### Apache Kafka

Kafka receives and stores events in different topics.

Main topics:

- `transactions-online`
- `transactions-pos`
- `transactions-aggregated`
- `alerts`
- `transactions-dlq`

### Apache Flink

Flink consumes Kafka events and performs real-time processing.

The system includes:

- Aggregation job
- Anomaly detection job

### Elasticsearch

Elasticsearch stores processed results and alerts so they can be queried and visualized.

### Kibana

Kibana provides dashboards for real-time monitoring and analysis.

## Docker Compose

The system is orchestrated using Docker Compose.

The main command to start the stack is:

```bash
docker compose up -d --build
```

The stack includes:

- Kafka
- Kafka UI
- Flink JobManager
- Flink TaskManager
- Flink jobs
- Elasticsearch
- Kibana