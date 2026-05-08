# Kafka Module

## Objective

The Kafka module is responsible for receiving transaction events from Python producers and making them available to Flink jobs.

Kafka is the messaging backbone of the VolgaTrace pipeline.

## Kafka Configuration

The project uses Kafka in KRaft mode with one broker/controller node.

Kafka exposes two ports:

| Port | Usage |
|---|---|
| `9092` | External clients, such as local Python producers |
| `9094` | Internal Docker network communication |

## Topics

| Topic | Partitions | Retention | Description |
|---|---:|---|---|
| `transactions-online` | 3 | 24h | Online transaction events |
| `transactions-pos` | 3 | 24h | POS transaction events |
| `transactions-aggregated` | 3 | 24h | Aggregated results from Flink |
| `alerts` | 3 | 24h | Anomaly alerts |
| `transactions-dlq` | 3 | 24h | Invalid or malformed messages |

## Topic Creation

Topics are created automatically by the `kafka-init` service when Docker Compose starts.

The topic retention is configured as:

```text
86400000 ms
```

This is equivalent to 24 hours.

## Kafka UI

Kafka UI is available at:

```text
http://localhost:8080
```

Kafka UI can be used to inspect:

- Existing topics
- Topic partitions
- Messages
- Message keys
- Message payloads

## Useful Commands

List topics:

```bash
docker compose exec kafka kafka-topics.sh --bootstrap-server localhost:9094 --list
```

Describe a topic:

```bash
docker compose exec kafka kafka-topics.sh --bootstrap-server localhost:9094 --describe --topic transactions-online
```

Consume ONLINE messages:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-online --from-beginning --max-messages 5
```

Consume POS messages:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-pos --from-beginning --max-messages 5
```

Consume aggregated messages:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-aggregated --from-beginning --max-messages 10
```

Consume alerts:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic alerts --from-beginning --max-messages 10
```

Consume DLQ messages:

```bash
docker compose exec kafka kafka-console-consumer.sh --bootstrap-server localhost:9094 --topic transactions-dlq --from-beginning --max-messages 10
```