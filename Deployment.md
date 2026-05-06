# 🔧 Deployment with Docker Compose

This tutorial shows how to deploy `@kozen/etl-mk` as two independent production-ready
services using Docker Compose. You will stand up a full stack: Zookeeper, Kafka, a Kafka
UI, a local MongoDB replica set, and **two separate ETL services**, each with its own
lifecycle, restarts, and logs.

By the end you will have two independent running pipelines:
- **`etl-mk` service:** MongoDB `orders` collection → Kafka topic `orders.events`
- **`etl-km` service:** Kafka topic `orders.events` → MongoDB `orders_archive` collection

Splitting the two services lets you scale, restart, or deploy each pipeline independently
without affecting the other.

---

## ⚡ Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) 24+ or Docker Engine + Compose v2
- Node.js 18+ (only needed on the host to install `@kozen/etl-mk`)
- `@kozen/etl-mk` published to npm (or accessible via a private registry)

**Note:** Change streams require a MongoDB replica set. This tutorial uses a single-node
replica set running in Docker. For production, use MongoDB Atlas or a multi-node deployment.

---

## 🚀 Step by step

### 📥 1. Create the project structure

Create a directory for the deployment and set up the file layout:

```bash
mkdir etl-orders && cd etl-orders
mkdir delegates
```

Expected layout when complete:

```
etl-orders/
├── docker-compose.yml    ← full stack definition (two ETL services)
├── Dockerfile            ← shared image for both ETL services
├── package.json          ← shared runtime dependencies
├── .env.mk               ← MK pipeline config only
├── .env.km               ← KM pipeline config only
└── delegates/
    ├── orders.mjs        ← MK delegate: MongoDB change → Kafka message
    └── archive.mjs       ← KM delegate: Kafka message → MongoDB document
```

Both ETL services share the same Docker image. The `command:` override in
`docker-compose.yml` selects which pipeline each container runs.

**Why two separate env files?** The ETL module activates a pipeline whenever its
configuration variables are present in the environment. If both `KOZEN_ETL_MK_*` and
`KOZEN_ETL_KM_*` variables exist in the same container, both pipelines start — exactly
what we want to avoid. Giving each service its own env file ensures each container sees
only the variables for its pipeline.

---

### 🤖 2. Create the MK delegate

The MK delegate receives MongoDB change stream events and returns the Kafka message payload.
Return `null` to skip an event without publishing.

```javascript
// delegates/orders.mjs

/**
 * Called for every insert on the 'orders' collection.
 * Returns the Kafka payload. Return null to skip.
 */
export async function insert(change, tools) {
  const doc = change.fullDocument;
  return {
    eventType: 'order.created',
    orderId:   doc._id.toString(),
    customerId: doc.customerId,
    total:     doc.total,
    status:    doc.status,
    ts:        new Date().toISOString()
  };
}

/**
 * Called for every update on the 'orders' collection.
 * Publishes only when the status field changes.
 */
export async function update(change, tools) {
  const updated = change.updateDescription?.updatedFields ?? {};
  if (!updated.status) return null;

  return {
    eventType: 'order.status_changed',
    orderId:   change.documentKey._id.toString(),
    status:    updated.status,
    ts:        new Date().toISOString()
  };
}

// Omit delete/replace handlers to skip those operation types silently.
```

**Note:** `tools.setMessageKey(orderId)` overrides the Kafka message key, useful for
partition routing. `tools.setMessageHeaders({ 'x-source': 'orders-etl' })` adds Kafka
headers. Both are optional.

---

### 🤖 3. Create the KM delegate

The KM delegate receives the raw Kafka message (already JSON-parsed) and returns the
document to write to MongoDB. Return `null` to skip the write.

```javascript
// delegates/archive.mjs

/**
 * Called for every message from 'orders.events'.
 * Returns the document to insert into 'orders_archive'.
 */
export async function message(msg, tools) {
  return {
    ...msg,
    archivedAt:     new Date(),
    archiveSource:  tools.collectionName,
    archiveVersion: 1
  };
}
```

**Note:** `tools.db` and `tools.collection` give direct MongoDB access if you need to
query other collections before deciding what to write. `tools.assistant` exposes the Kozen
IoC container to resolve other registered services (e.g., `@kozen/secret`).

---

### 📝 4. Create package.json for the ETL service

This `package.json` is for the Docker image; it is shared by both ETL services and
declares only the runtime dependencies needed inside the container.

```json
{
  "name": "orders-etl",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "@kozen/engine": "^1.1.15",
    "@kozen/etl-mk": "^1.0.0"
  }
}
```

---

### 📝 5. Create the shared Dockerfile

A single image is built once and reused by both services. The `command:` in
`docker-compose.yml` selects the pipeline action at runtime.

```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

# Install runtime dependencies only
COPY package*.json ./
RUN npm ci --omit=dev

# Copy delegate files
COPY delegates/ ./delegates/

# Default command — overridden by each service in docker-compose.yml
CMD ["npx", "kozen", "--moduleLoad=@kozen/etl-mk", "--action=etl:mk:start"]
```

**Note:** The delegates directory is baked into the image. If you need to update delegates
without rebuilding, mount them as a Docker volume instead:
```yaml
volumes:
  - ./delegates:/app/delegates
```

---

### 📝 6. Create the environment files

Each service gets its **own** env file containing only the variables for its pipeline.
This prevents the ETL module from activating both pipelines in a single container.

**`.env.mk`** — loaded exclusively by the `etl-mk` service:

```bash
# .env.mk — MongoDB → Kafka pipeline only. DO NOT commit this file.

KOZEN_ETL_MK_SOURCE_URI=mongodb://mongodb:27017/mydb?replicaSet=rs0
KOZEN_ETL_MK_SOURCE_DATABASE=mydb
KOZEN_ETL_MK_SOURCE_COLLECTION=orders
KOZEN_ETL_MK_DESTINATION_BROKERS=kafka:29092
KOZEN_ETL_MK_DESTINATION_TOPIC=orders.events
KOZEN_ETL_MK_DELEGATE_FILE=/app/delegates/orders.mjs
# KOZEN_ETL_MK_DLQ_TOPIC=orders.events-dlq

KOZEN_LOG_LEVEL=INFO
KOZEN_LOG_TYPE=object
```

**`.env.km`** — loaded exclusively by the `etl-km` service:

```bash
# .env.km — Kafka → MongoDB pipeline only. DO NOT commit this file.

KOZEN_ETL_KM_SOURCE_BROKERS=kafka:29092
KOZEN_ETL_KM_SOURCE_TOPIC=orders.events
KOZEN_ETL_KM_SOURCE_GROUP_ID=etl-orders-group
KOZEN_ETL_KM_DESTINATION_URI=mongodb://mongodb:27017/mydb?replicaSet=rs0
KOZEN_ETL_KM_DESTINATION_DATABASE=mydb
KOZEN_ETL_KM_DESTINATION_COLLECTION=orders_archive
KOZEN_ETL_KM_DELEGATE_FILE=/app/delegates/archive.mjs
# KOZEN_ETL_KM_WRITE_MODE=insert
# KOZEN_ETL_KM_DLQ_TOPIC=orders.events-dlq
# KOZEN_ETL_KM_RETRY_ATTEMPTS=3
# KOZEN_ETL_KM_RETRY_DELAY_MS=1000

KOZEN_LOG_LEVEL=INFO
KOZEN_LOG_TYPE=object
```

Add both files to `.gitignore`:

```bash
echo ".env.mk" >> .gitignore
echo ".env.km" >> .gitignore
```

**Note:** Kafka brokers use the **internal** address `kafka:29092` (container-to-container
communication). If you also connect from the host (e.g., from a local test script), use
`localhost:9092`; these are two listeners on the same broker, explained in Step 7.

---

### 📝 7. Create docker-compose.yml

This file defines the full stack with **two independent ETL services**. Both services are
built from the same image; the `command:` override selects which pipeline each container
runs. Key points:

- **Kafka dual listeners**: `PLAINTEXT://localhost:9092` for host access, `PLAINTEXT_INTERNAL://kafka:29092` for container-to-container. Without this, the ETL containers get `localhost:9092` from Kafka's metadata response and cannot connect.
- **Kafka UI**: bootstrap servers fixed to `kafka:29092` (the original example pointed to Zookeeper, which is incorrect).
- **MongoDB replica set**: change streams require a replica set; a `mongo-init` sidecar initialises it on first start.
- **`etl-mk` service**: runs the MongoDB→Kafka pipeline (`etl:mk:start`). Loads only `.env.mk`, so no KM variables are present and the KM pipeline is never activated.
- **`etl-km` service**: runs the Kafka→MongoDB pipeline (`etl:km:start`). Loads only `.env.km`, so no MK variables are present and the MK pipeline is never activated. Can be scaled or restarted independently of `etl-mk`.

```yaml
# docker-compose.yml
version: '3.8'

services:

  # ── Zookeeper ────────────────────────────────────────────────────────────────
  zookeeper:
    image: confluentinc/cp-zookeeper:7.4.0
    hostname: zookeeper
    container_name: zookeeper
    ports:
      - "2181:2181"
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    volumes:
      - zookeeper_data:/var/lib/zookeeper
    healthcheck:
      test: ["CMD", "bash", "-c", "echo ruok | nc localhost 2181"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Kafka ─────────────────────────────────────────────────────────────────────
  # Two listeners:
  #   PLAINTEXT://localhost:9092      → host machine access
  #   PLAINTEXT_INTERNAL://kafka:29092 → container-to-container access
  kafka:
    image: confluentinc/cp-kafka:7.4.0
    hostname: kafka
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,PLAINTEXT_INTERNAL://0.0.0.0:29092
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092,PLAINTEXT_INTERNAL://kafka:29092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_INTERNAL:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT_INTERNAL
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"
    volumes:
      - kafka_data:/var/lib/kafka/data
    depends_on:
      zookeeper:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "kafka-broker-api-versions", "--bootstrap-server", "localhost:9092"]
      interval: 15s
      timeout: 10s
      retries: 10

  # ── Kafka UI ──────────────────────────────────────────────────────────────────
  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    container_name: kafka-ui
    ports:
      - "8181:8080"
    environment:
      DYNAMIC_CONFIG_ENABLED: "true"
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:29092
    depends_on:
      kafka:
        condition: service_healthy

  # ── MongoDB (single-node replica set for change streams) ──────────────────────
  mongodb:
    image: mongo:7
    hostname: mongodb
    container_name: mongodb
    ports:
      - "27017:27017"
    command: ["--replSet", "rs0", "--bind_ip_all"]
    volumes:
      - mongodb_data:/data/db
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh --quiet
      interval: 10s
      timeout: 5s
      retries: 10

  # ── Replica set initialisation (runs once, exits) ────────────────────────────
  mongo-init:
    image: mongo:7
    container_name: mongo-init
    depends_on:
      mongodb:
        condition: service_healthy
    entrypoint: >
      mongosh --host mongodb:27017 --eval
      "try { rs.status() } catch(e) { rs.initiate({ _id: 'rs0', members: [{ _id: 0, host: 'mongodb:27017' }] }) }"
    restart: "no"

  # ── MK service: MongoDB → Kafka ───────────────────────────────────────────────
  # env_file: .env.mk — only MK variables; KM pipeline is never activated here.
  etl-mk:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: etl-mk
    command: ["npx", "kozen", "--moduleLoad=@kozen/etl-mk", "--action=etl:mk:start"]
    env_file: .env.mk
    depends_on:
      kafka:
        condition: service_healthy
      mongodb:
        condition: service_healthy
    restart: on-failure
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  # ── KM service: Kafka → MongoDB ───────────────────────────────────────────────
  # env_file: .env.km — only KM variables; MK pipeline is never activated here.
  etl-km:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: etl-km
    command: ["npx", "kozen", "--moduleLoad=@kozen/etl-mk", "--action=etl:km:start"]
    env_file: .env.km
    depends_on:
      kafka:
        condition: service_healthy
      mongodb:
        condition: service_healthy
    restart: on-failure
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

volumes:
  zookeeper_data:
  kafka_data:
  mongodb_data:
```

---

### 🧑‍💻 8. Build and start the stack

```bash
# Build the shared ETL image (used by both services)
docker compose build etl-mk

# Start the full stack (detached)
docker compose up -d

# Follow logs for the MK service (MongoDB → Kafka)
docker compose logs -f etl-mk

# Follow logs for the KM service (Kafka → MongoDB)
docker compose logs -f etl-km

# Follow both ETL services at once
docker compose logs -f etl-mk etl-km
```

Expected log output on a healthy start:

```
etl-mk  | { level: 'INFO', src: 'EtlMk:KafkaProducer:connect', message: 'Kafka producer connected', data: { brokers: ['kafka:29092'] } }
etl-mk  | { level: 'INFO', src: 'EtlMk:MongoToKafka:start',    message: 'Change stream opened',     data: { database: 'mydb', collection: 'orders' } }

etl-km  | { level: 'INFO', src: 'EtlKm:KafkaConsumer:connect', message: 'Kafka consumer connected', data: { brokers: ['kafka:29092'], groupId: 'etl-orders-group' } }
etl-km  | { level: 'INFO', src: 'EtlKm:MongoWriter:connect',   message: 'MongoDB writer connected' }
etl-km  | { level: 'INFO', src: 'EtlKm:KafkaToMongo:start',    message: 'Pipeline started',         data: { topic: 'orders.events', collection: 'orders_archive' } }
```

You can restart each service independently without touching the other:

```bash
docker compose restart etl-mk   # restart only the MongoDB→Kafka pipeline
docker compose restart etl-km   # restart only the Kafka→MongoDB pipeline
```

---

### ✅ 9. Validate the pipeline

**Validate each service before starting** (runs the service in validate mode):

```bash
# Validate the MK pipeline (MongoDB → Kafka)
docker compose run --rm etl-mk \
  npx kozen --moduleLoad=@kozen/etl-mk --action=etl:mk:validate

# Validate the KM pipeline (Kafka → MongoDB)
docker compose run --rm etl-km \
  npx kozen --moduleLoad=@kozen/etl-mk --action=etl:km:validate
```

**Check all services are running:**

```bash
docker compose ps
```

```
NAME          STATUS          PORTS
zookeeper     Up (healthy)    0.0.0.0:2181->2181/tcp
kafka         Up (healthy)    0.0.0.0:9092->9092/tcp
kafka-ui      Up              0.0.0.0:8181->8080/tcp
mongodb       Up (healthy)    0.0.0.0:27017->27017/tcp
mongo-init    Exited (0)
etl-mk        Up
etl-km        Up
```

**Open Kafka UI** at [http://localhost:8181](http://localhost:8181): the `local` cluster
should show the broker connected and the `orders.events` topic created.

---

### 🔍 10. Test the end-to-end flow

Insert a document from the host to trigger the MK pipeline:

```bash
mongosh "mongodb://localhost:27017/mydb?replicaSet=rs0" --eval '
  db.orders.insertOne({
    customerId: "cust-001",
    total: 99.90,
    status: "confirmed",
    createdAt: new Date()
  })
'
```

Watch both ETL service logs:

```bash
docker compose logs -f etl-mk etl-km
```

```
etl-mk  | { level: 'INFO', src: 'EtlMk:MongoToKafka:onChange',  message: 'Event published',  data: { operationType: 'insert', topic: 'orders.events', durationMs: 8 } }
etl-km  | { level: 'INFO', src: 'EtlKm:KafkaToMongo:onMessage', message: 'Message written',  data: { collection: 'orders_archive' } }
```

Confirm the archived document:

```bash
mongosh "mongodb://localhost:27017/mydb?replicaSet=rs0" --eval '
  printjson(db.orders_archive.findOne({ "orderId": { $exists: true } }))
'
```

---

## ❌ Troubleshooting

### etl-mk or etl-km exits immediately with "No delegates defined"

The env file for that service is not being loaded, or the `DELEGATE_FILE` variable is
missing. Check that `.env.mk` and `.env.km` both exist and that the delegate paths inside
the container are correct.

```bash
docker compose run --rm etl-mk printenv | grep KOZEN
docker compose run --rm etl-km printenv | grep KOZEN
```

Each service should show **only** its own pipeline variables. If you see both
`KOZEN_ETL_MK_*` and `KOZEN_ETL_KM_*` in the same container, you are still using a
shared `.env` file — split it into `.env.mk` and `.env.km` as described in Step 6.

### Kafka connection refused: `localhost:9092`

An ETL container is using `localhost:9092` instead of `kafka:29092`. Verify that
`.env.mk` sets `KOZEN_ETL_MK_DESTINATION_BROKERS=kafka:29092` and `.env.km` sets
`KOZEN_ETL_KM_SOURCE_BROKERS=kafka:29092`.
`localhost` inside a container resolves to the container itself, not the host.

### MongoDB: "not primary and secondaryOk=false"

The replica set was not initialised. Check that `mongo-init` exited with code 0:

```bash
docker compose logs mongo-init
```

If it failed, run the init command manually:

```bash
docker compose exec mongodb mongosh --eval \
  "rs.initiate({ _id: 'rs0', members: [{ _id: 0, host: 'mongodb:27017' }] })"
```

### Change stream error: "not a replica set"

You are connecting to a standalone MongoDB instance. Change streams require a replica set.
Confirm the URI includes `?replicaSet=rs0` and that the `mongo-init` step completed
successfully.

### Kafka consumer never receives messages

Confirm the consumer group ID (`KOZEN_ETL_KM_SOURCE_GROUP_ID`) and topic name match.
Kafka UI at [http://localhost:8181](http://localhost:8181) → Topics → `orders.events` →
Consumer Groups shows active consumers.

### Only one ETL service is failing

Because `etl-mk` and `etl-km` are independent services, a failure in one does not affect
the other. Use `docker compose logs etl-mk` or `docker compose logs etl-km` to inspect
each service in isolation. Restart only the affected service:

```bash
docker compose restart etl-mk   # or etl-km
```

---

## 📚 References

- [Get Started](https://github.com/kozen-labs/etl-mk/wiki/Get-Started): first-run walkthrough
- [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration): full variable reference
- [Delegate Pattern](https://github.com/kozen-labs/etl-mk/wiki/Delegate): writing MK and KM handlers
- [Confluent Platform Docker Images](https://docs.confluent.io/platform/current/installation/docker/image-reference.html): official Confluent image reference
- [MongoDB Change Streams](https://www.mongodb.com/docs/manual/changeStreams/): replica set requirements
- [Kafka UI](https://github.com/provectus/kafka-ui): open source Kafka management UI
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY): usage terms and licence

---

← Previous: [Kozen Integration](https://github.com/kozen-labs/etl-mk/wiki/Kozen-Integration) | Next: [Contributing Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY) →
