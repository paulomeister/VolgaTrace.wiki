# System Bootstrap

## Objective

The VolgaTrace project is fully reproducible through Docker Compose.

The system automatically initializes:

- Kafka
- Topics
- Kafka Connect
- Elasticsearch templates
- Kibana dashboards
- Flink jobs

using bootstrap scripts and one-shot services.

---

# Main Bootstrap Script

File:

```text
scripts/bootstrap.sh
```

## Responsibilities

Coordinates startup order for:

- Kafka
- Elasticsearch
- Kibana
- Connectors
- Dashboards

---

# Kafka Bootstrap

## Kafka Init Service

Docker Compose service:

```text
kafka-init
```

## Responsibilities

Creates Kafka topics automatically.

Topics include:

- transactions-online
- transactions-pos
- transactions-aggregated
- alerts
- transactions-dlq

---

# Kafka Connect Bootstrap

File:

```text
scripts/bootstrap-connect.sh
```

## Responsibilities

1. Waits for Kafka Connect.
2. Creates Elasticsearch connectors.
3. Verifies connector registration.

---

# Elasticsearch Bootstrap

File:

```text
scripts/bootstrap-es.sh
```

## Responsibilities

1. Waits for Elasticsearch readiness.
2. Creates index templates.
3. Applies mappings automatically.

---

# Kibana Bootstrap

Files:

```text
init/kibana.sh
dashboard-init.sh
```

## Responsibilities

1. Waits for Kibana readiness.
2. Imports dashboards automatically.
3. Synchronizes dashboard setup with Elasticsearch.

---

# Final Result

Running:

```bash
docker compose up -d --build
```

automatically leaves the system with:

| Component | Status |
|---|---|
| Kafka running | Ready |
| Topics created | Ready |
| Flink jobs loaded | Ready |
| Connectors active | Ready |
| Elasticsearch mapped | Ready |
| Kibana dashboards imported | Ready |

No manual initialization is required.