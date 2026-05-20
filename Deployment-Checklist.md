# Deployment Checklist

## Objective

Ensure the system is fully operational before demo or grading.

---

## 1. Docker Environment

✔ Docker Desktop running  
✔ No container conflicts  

```bash
docker compose down -v
docker compose up -d --build
```

---

## 2. Kafka Validation

✔ Kafka is healthy  
✔ Topics exist  

```bash
docker compose exec kafka kafka-topics.sh --bootstrap-server localhost:9094 --list
```

Expected:

- transactions-online
- transactions-pos
- transactions-aggregated
- alerts
- transactions-dlq

---

## 3. Flink Validation

✔ JobManager running  
✔ TaskManager running  
✔ Jobs submitted automatically  

Check:

```text
http://localhost:8081
```

---

## 4. Producer Validation

Run:

```bash
python producers\producer_online.py --rate 60
python producers\producer_pos.py --rate 60
```

Expected:

- stable throughput logs
- no continuous failures

---

## 5. Kafka Output Validation

Check:

```bash
transactions-aggregated
alerts
transactions-dlq
```

---

## 6. Elasticsearch Validation

✔ Indices created  
✔ Data flowing from Kafka Connect  

Check:

```text
http://localhost:9200/_cat/indices
```

---

## 7. Kibana Validation

✔ Dashboards imported  
✔ Visualizations loading  

Open:

```text
http://localhost:5601
```

---

## Final Condition

System is considered READY if:

✔ Producers running  
✔ Kafka receiving messages  
✔ Flink jobs active  
✔ Elasticsearch receiving data  
✔ Kibana showing dashboards  