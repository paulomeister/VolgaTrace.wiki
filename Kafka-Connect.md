# Kafka Connect

## Objective

Kafka Connect is responsible for transferring streaming data from Kafka into Elasticsearch automatically.

This layer removes the need for custom persistence code.

## Main Connector

### Elasticsearch Sink Connector

Configuration file:

```text
connectors/elasticsearch-sink.json
```

## Responsibilities

The connector:

- Reads Kafka topics
- Consumes JSON messages
- Sends documents into Elasticsearch
- Creates indices automatically
- Supports upsert mode
- Avoids duplicate documents

## Source Topics

The connector consumes:

| Topic |
|---|
| transactions-online |
| transactions-pos |
| transactions-aggregated |
| alerts |

## Main Features

| Feature | Purpose |
|---|---|
| JSON parsing | Converts Kafka messages into Elasticsearch documents |
| Upsert mode | Prevents duplicated writes |
| Automatic indexing | Creates indices automatically |
| Streaming persistence | Real-time persistence into Elasticsearch |

## Automatic Initialization

The connector is automatically created during startup.

Initialization script:

```text
init/connectors.sh
```

This script:

1. Waits for Kafka Connect.
2. Calls the REST API.
3. Creates connectors automatically.
4. Avoids manual setup.

## Manual Recreation

Alternative script:

```text
scripts/create-connectors.sh
```

Useful for:

- Debugging
- Connector reset
- Manual recreation

## Pipeline Position

```text
Kafka
   ↓
Kafka Connect
   ↓
Elasticsearch
```