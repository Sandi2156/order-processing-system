# Node.js Kafka Order Starter

## Requirements

- Docker & Docker Compose
- (Optional) jq for testing sample requests

## Quick start

1. Start the platform:

```
docker compose up --build
```

2. (Optional) create topics from host (or the script included):

```
# run the script inside the docker network after compose brings up
bash scripts/create-topics.sh
```

3. Create an order

```
curl -X POST http://localhost:3001/orders -H 'Content-Type: application/json' -d '{"userId":"user-1","items":[{"productId":"product-1","quantity":1,"price":9.99}]}'
```

4. Watch logs for inventory reservation, payment, and notification in the docker-compose logs or Kafka UI at http://localhost:8080

## Notes

- This starter uses in-memory stores for brevity. Replace with Postgres / Redis for production.
- Messages are JSON for simplicity. Integrate Avro + Schema Registry for robust schema evolution.
- Add idempotency persistence, transactional outbox, and robust retries for production readiness.
# order-processing-system
