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

## Main Pipeline Flow

```text
Python Producers
      ↓
Apache Kafka
      ↓
Apache Flink Jobs
      ↓
Kafka Output Topics
      ↓
Elasticsearch
      ↓
Kibana Dashboards