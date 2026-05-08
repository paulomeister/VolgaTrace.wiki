# VolgaTrace — Real-time Financial Transaction Pipeline

VolgaTrace is a real-time financial transaction processing system built with Apache Kafka, Apache Flink, Elasticsearch, Kibana, Docker Compose, and Python producers.

The system simulates financial transaction events from two channels: ONLINE and POS. These events are ingested into Kafka, processed by Flink jobs, persisted into Elasticsearch, and visualized through Kibana dashboards.

## Project Objective

Implement a complete real-time streaming pipeline that:

- Ingests events from multiple sources.
- Processes data streams using Apache Flink.
- Applies time-window aggregations.
- Detects anomalies in real time.
- Persists processed results.
- Visualizes metrics and alerts through dashboards.
- Measures throughput and latency.

## Main Technologies

- Apache Kafka
- Apache Flink
- Elasticsearch
- Kibana
- Docker Compose
- Python
- Kafka UI

## Main Requirements Covered

| Requirement | Description | Status |
|---|---|---|
| R2.1 | Kafka with at least 3 topics and 24h retention | Implemented |
| R2.2 | Two Python producers with at least 100 events/sec combined | Implemented |
| R2.3 | Flink tumbling window aggregation job | Implemented |
| R2.4 | Flink real-time anomaly detection job | Implemented / In progress |
| R2.5 | Persist results in Elasticsearch | In progress |
| R2.6 | Kibana dashboard with 5 visualizations | In progress |
| R2.7 | Latency and throughput report | In progress |
| R2.8 | DLQ and error handling | In progress |

## Wiki Navigation

- [Project Overview](Project-Overview)
- [System Architecture](System-Architecture)
- [Message Contract](Message-Contract)
- [Local Execution Guide](Local-Execution-Guide)
- [Kafka Module](Kafka-Module)
- [Producers](Producers)
- [Flink Aggregation Job](Flink-Aggregation-Job)
- [Flink Anomaly Detection Jobs](Flink-Anomaly-Detection-Jobs)
- [Elasticsearch and Kibana](Elasticsearch-and-Kibana)
- [Test Cases](Test-Cases)
- [Troubleshooting](Troubleshooting)
- [Team Responsibilities](Team-Responsibilities)