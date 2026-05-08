# 🔧 Deployment

`@kozen/etl-mk` runs as two independent processes: a **producer** (MongoDB → Kafka) and a
**consumer** (Kafka → MongoDB). **The module name never changes** — only the env file tells
each process which role to play.

| Process | Kafka role | Env file | Direction |
|---|---|---|---|
| `etl-mk` | **Producer** — publishes events to Kafka | `.env.mk` | MongoDB → Kafka |
| `etl-km` | **Consumer** — reads events from Kafka | `.env.km` | Kafka → MongoDB |

```bash
# Producer: MongoDB is source, Kafka is destination
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env.mk

# Consumer: Kafka is source, MongoDB is destination
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env.km
```

The module loaded with `--moduleLoad=@kozen/etl-mk` is always the same. What changes is
the env file: `.env.mk` carries the MongoDB-source variables that activate the producer
pipeline, and `.env.km` carries the Kafka-source variables that activate the consumer
pipeline.

---

## 🎯 Why two separate processes?

Running the producer and consumer as independent processes (rather than one bidirectional
process) is the recommended deployment model because it enables **independent scaling**.

In practice, the producer and consumer have different throughput profiles:

- A spike in MongoDB inserts increases producer load → add more **producer** instances.
- A growing Kafka backlog increases consumer load → add more **consumer** instances.

Keeping both directions in one process means you cannot scale one without scaling the
other. Splitting them gives you:

| Benefit | Explanation |
|---|---|
| **Independent scaling** | Scale producers or consumers separately based on actual load |
| **Independent restarts** | A failing consumer does not interrupt the running producer |
| **Independent deploys** | Ship a new consumer version without downtime on the producer |
| **Independent monitoring** | Separate logs, metrics, and alerts per role |
| **Kafka partition assignment** | Multiple consumer instances with the same group ID get automatic partition distribution from Kafka |

---

## 🖥️ Manual deployment

Manual deployment runs both processes directly on the host with `npx`. It is the simplest
starting point and the foundation for understanding what Docker Compose automates.

### Prerequisites

- Node.js ≥ 18
- A running Kafka broker (`localhost:9092`)
- A MongoDB **replica set** (required for change streams; standalone not supported)

### 📥 1. Install the module

```bash
npm install @kozen/etl-mk
```

### 🤖 2. Write the delegates

A delegate contains only your business logic — no SDK imports, no connection code.

**Producer delegate** (`delegates/orders.mjs`) — called on each MongoDB change:

```javascript
// delegates/orders.mjs
export async function insert(change, tools) {
  const doc = change.fullDocument;
  return {
    eventType:  'order.created',
    orderId:    doc._id.toString(),
    customerId: doc.customerId,
    total:      doc.total,
    status:     doc.status,
    ts:         new Date().toISOString()
  };
}

export async function update(change, tools) {
  const updated = change.updateDescription?.updatedFields ?? {};
  if (!updated.status) return null; // skip non-status changes
  return {
    eventType: 'order.status_changed',
    orderId:   change.documentKey._id.toString(),
    status:    updated.status,
    ts:        new Date().toISOString()
  };
}
```

**Consumer delegate** (`delegates/archive.mjs`) — called for each Kafka message:

```javascript
// delegates/archive.mjs
export async function message(msg, tools) {
  return {
    ...msg,
    archivedAt:     new Date(),
    archiveSource:  tools.collectionName,
    archiveVersion: 1
  };
}
```

### 📝 3. Create the env files

**`.env.mk`** — producer configuration (MongoDB source → Kafka destination):

```bash
# .env.mk — DO NOT commit this file
KOZEN_ETL_MK_SOURCE_URI=mongodb+srv://user:pass@cluster.mongodb.net/
KOZEN_ETL_MK_SOURCE_DATABASE=mydb
KOZEN_ETL_MK_SOURCE_COLLECTION=orders
KOZEN_ETL_MK_DESTINATION_BROKERS=localhost:9092
KOZEN_ETL_MK_DESTINATION_TOPIC=orders.events
KOZEN_ETL_MK_DELEGATE_FILE=./delegates/orders.mjs
KOZEN_LOG_LEVEL=INFO
```

**`.env.km`** — consumer configuration (Kafka source → MongoDB destination):

```bash
# .env.km — DO NOT commit this file
KOZEN_ETL_KM_SOURCE_BROKERS=localhost:9092
KOZEN_ETL_KM_SOURCE_TOPIC=orders.events
KOZEN_ETL_KM_SOURCE_GROUP_ID=etl-orders-group
KOZEN_ETL_KM_DESTINATION_URI=mongodb+srv://user:pass@cluster.mongodb.net/
KOZEN_ETL_KM_DESTINATION_DATABASE=mydb
KOZEN_ETL_KM_DESTINATION_COLLECTION=orders_archive
KOZEN_ETL_KM_DELEGATE_FILE=./delegates/archive.mjs
KOZEN_LOG_LEVEL=INFO
```

Add both files to `.gitignore`:

```bash
echo ".env.mk" >> .gitignore
echo ".env.km" >> .gitignore
```

**Note:** The `--moduleLoad` flag is always `@kozen/etl-mk` for both processes. The env
file is what activates the pipeline direction — not the module name, not the action name.

### ✅ 4. Validate and start

Always validate before starting a long-running pipeline:

```bash
# Validate and start the producer (terminal 1)
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:validate --envFile=.env.mk
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start   --envFile=.env.mk
```

```bash
# Validate and start the consumer (terminal 2)
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:validate --envFile=.env.km
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start   --envFile=.env.km
```

Run each command in a separate terminal. Both processes stay alive listening for events.
Send `SIGINT` (Ctrl+C) to stop either one gracefully.

### 📈 Scaling manually

To add more consumer instances and clear a Kafka backlog, start additional processes with
the same `.env.km`. Kafka distributes topic partitions across all instances in the same
consumer group automatically:

```bash
# Terminal 2 — consumer instance 1
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env.km

# Terminal 3 — consumer instance 2 (same GROUP_ID → Kafka auto-assigns partitions)
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env.km
```

The producer is stateless and can be multiplied the same way if MongoDB change stream
throughput requires it.

**Note:** For production, Docker Compose makes scaling and lifecycle management much easier
than managing terminals — covered in the next section.

---

## 🐳 Docker Compose deployment

Docker Compose formalises the two-process model into managed containers with health checks,
restart policies, structured logging, and one-command scaling. The same two-process
architecture applies — one container per role, same module, different env file.

**Why Docker Compose over manual processes?**
- `docker compose up -d` starts Kafka, MongoDB, and both ETL services in the correct dependency order.
- Health checks prevent ETL containers from connecting before Kafka and MongoDB are ready.
- `restart: on-failure` recovers a crashed container without human intervention.
- `docker compose scale etl-km=3` adds two more consumer instances in a single command.

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) 24+ or Docker Engine + Compose v2

**Note:** Change streams require a MongoDB replica set. This tutorial includes a
single-node replica set running in Docker. For production, use MongoDB Atlas or a
multi-node deployment.

---

### 📥 1. Create the project structure

```bash
mkdir etl-orders && cd etl-orders
mkdir delegates
```

Expected layout when complete:

```
etl-orders/
├── docker-compose.yml    ← full stack definition
├── Dockerfile            ← shared image (producer and consumer use the same image)
├── package.json          ← shared runtime dependencies
├── .env.mk               ← producer config only (MongoDB → Kafka)
├── .env.km               ← consumer config only (Kafka → MongoDB)
└── delegates/
    ├── orders.mjs        ← producer delegate: MongoDB change → Kafka payload
    └── archive.mjs       ← consumer delegate: Kafka message → MongoDB document
```

Both ETL services share the same Docker image. **What differs is the env file** each
container receives — not the image, not the module, not the action.

---

### 🤖 2. Create the producer delegate

```javascript
// delegates/orders.mjs
export async function insert(change, tools) {
  const doc = change.fullDocument;
  return {
    eventType:  'order.created',
    orderId:    doc._id.toString(),
    customerId: doc.customerId,
    total:      doc.total,
    status:     doc.status,
    ts:         new Date().toISOString()
  };
}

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
```

**Note:** `tools.setMessageKey(orderId)` overrides the Kafka message key for partition
routing. `tools.setMessageHeaders({ 'x-source': 'orders-etl' })` adds Kafka headers. Both
are optional.

---

### 🤖 3. Create the consumer delegate

```javascript
// delegates/archive.mjs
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
query other collections before deciding what to write.

---

### 📝 4. Create package.json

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

```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY delegates/ ./delegates/

# Default command — overridden by each service in docker-compose.yml
CMD ["npx", "kozen", "--moduleLoad=@kozen/etl-mk", "--action=etl-mk:start"]
```

**Note:** Delegates are baked into the image. To update them without rebuilding, mount as
a volume instead:
```yaml
volumes:
  - ./delegates:/app/delegates
```

---

### 📝 6. Create the environment files

In Docker, Kafka is not reachable at `localhost` — containers must use the service name
`kafka` and the **internal listener port** `29092`.

**`.env.mk`** — producer (loaded only by the `etl-mk` container):

```bash
# .env.mk — MongoDB → Kafka (producer). DO NOT commit this file.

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

**`.env.km`** — consumer (loaded only by the `etl-km` container):

```bash
# .env.km — Kafka → MongoDB (consumer). DO NOT commit this file.

KOZEN_ETL_KM_SOURCE_BROKERS=kafka:29092
KOZEN_ETL_KM_SOURCE_TOPIC=orders.events
KOZEN_ETL_KM_SOURCE_GROUP_ID=etl-orders-group
KOZEN_ETL_KM_DESTINATION_URI=mongodb://mongodb:27017/mydb?replicaSet=rs0
KOZEN_ETL_KM_DESTINATION_DATABASE=mydb
KOZEN_ETL_KM_DESTINATION_COLLECTION=orders_archive
KOZEN_ETL_KM_DELEGATE_FILE=/app/delegates/archive.mjs
# KOZEN_ETL_KM_DESTINATION_WRITE_MODE=insert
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

**Note:** `kafka:29092` is the internal container-to-container listener. Use
`localhost:9092` only from the host machine. See Step 7 for the dual-listener setup.

---

### 📝 7. Create docker-compose.yml

Two ETL services, same image, different env file:

- **`etl-mk`**: loads `.env.mk` → producer pipeline activates (MK vars present, KM vars absent)
- **`etl-km`**: loads `.env.km` → consumer pipeline activates (KM vars present, MK vars absent)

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

  # ── MongoDB (single-node replica set — required for change streams) ────────────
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

  # ── Producer: MongoDB → Kafka ─────────────────────────────────────────────────
  # .env.mk contains only MK variables — KM pipeline never activates in this container.
  etl-mk:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: etl-mk
    command: ["npx", "kozen", "--moduleLoad=@kozen/etl-mk", "--action=etl-mk:start"]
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

  # ── Consumer: Kafka → MongoDB ─────────────────────────────────────────────────
  # .env.km contains only KM variables — MK pipeline never activates in this container.
  # Scale this service to add more consumer instances:
  #   docker compose scale etl-km=3
  etl-km:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: etl-km
    command: ["npx", "kozen", "--moduleLoad=@kozen/etl-mk", "--action=etl-mk:start"]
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

# Follow logs for the producer (MongoDB → Kafka)
docker compose logs -f etl-mk

# Follow logs for the consumer (Kafka → MongoDB)
docker compose logs -f etl-km

# Follow both services at once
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
docker compose restart etl-mk   # restart only the producer
docker compose restart etl-km   # restart only the consumer
```

---

### ✅ 9. Validate the pipelines

Run each service in validate mode before the full stack comes up:

```bash
# Validate the producer
docker compose run --rm etl-mk \
  npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:validate

# Validate the consumer
docker compose run --rm etl-km \
  npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:validate
```

Check all services are healthy:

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

Open Kafka UI at [http://localhost:8181](http://localhost:8181) — the `local` cluster
should show the broker connected and the `orders.events` topic created.

---

### 🔍 10. Test the end-to-end flow

Insert a document from the host to trigger the producer:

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

Watch both services process it:

```bash
docker compose logs -f etl-mk etl-km
```

```
etl-mk  | { level: 'INFO', src: 'EtlMk:MongoToKafka:onChange',  message: 'Event published', data: { operationType: 'insert', topic: 'orders.events' } }
etl-km  | { level: 'INFO', src: 'EtlKm:KafkaToMongo:onMessage', message: 'Message written', data: { collection: 'orders_archive' } }
```

Confirm the archived document:

```bash
mongosh "mongodb://localhost:27017/mydb?replicaSet=rs0" --eval '
  printjson(db.orders_archive.findOne({ "orderId": { $exists: true } }))
'
```

---

### 📈 Scaling with Docker Compose

To add more consumer instances (e.g., to clear a Kafka backlog):

```bash
docker compose scale etl-km=3
```

Kafka assigns partitions automatically across all three consumer instances in the same
group (`etl-orders-group`). The producer (`etl-mk`) continues running unchanged.

To scale producers:

```bash
docker compose scale etl-mk=2
```

**Note:** When scaling beyond one instance, remove the `container_name` field from
`docker-compose.yml` — Docker assigns unique names automatically when scaling.

---

## ❌ Troubleshooting

### Producer or consumer exits immediately with "No delegates defined"

The env file for that service is missing or the `DELEGATE_FILE` variable is absent. Check
that `.env.mk` and `.env.km` exist and that the delegate paths resolve inside the container.

```bash
docker compose run --rm etl-mk printenv | grep KOZEN
docker compose run --rm etl-km printenv | grep KOZEN
```

Each container should show **only** its own pipeline variables. If you see both
`KOZEN_ETL_MK_*` and `KOZEN_ETL_KM_*` in the same container, you are using a shared env
file — split it into `.env.mk` and `.env.km` as described in Step 6.

### Kafka connection refused: `localhost:9092`

An ETL container is using `localhost:9092` instead of `kafka:29092`. Verify that
`.env.mk` sets `KOZEN_ETL_MK_DESTINATION_BROKERS=kafka:29092` and `.env.km` sets
`KOZEN_ETL_KM_SOURCE_BROKERS=kafka:29092`. Inside a container, `localhost` resolves to
the container itself, not the host.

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
Confirm the URI includes `?replicaSet=rs0` and that `mongo-init` completed successfully.

### Consumer never receives messages

Confirm the consumer group ID (`KOZEN_ETL_KM_SOURCE_GROUP_ID`) and topic name match across
producer and consumer env files. Kafka UI at [http://localhost:8181](http://localhost:8181)
→ Topics → `orders.events` → Consumer Groups shows active consumers.

### Only one service is failing

Because producer and consumer are independent services, a failure in one does not affect
the other. Inspect each service separately:

```bash
docker compose logs etl-mk   # producer logs
docker compose logs etl-km   # consumer logs
docker compose restart etl-mk   # restart only the producer
docker compose restart etl-km   # restart only the consumer
```

---

## 📚 References

- [Get Started](https://github.com/kozen-labs/etl-mk/wiki/Get-Started): first-run walkthrough
- [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration): full variable reference
- [Delegate Pattern](https://github.com/kozen-labs/etl-mk/wiki/Delegate): writing producer and consumer handlers
- [Confluent Platform Docker Images](https://docs.confluent.io/platform/current/installation/docker/image-reference.html): official Confluent image reference
- [MongoDB Change Streams](https://www.mongodb.com/docs/manual/changeStreams/): replica set requirements
- [Kafka UI](https://github.com/provectus/kafka-ui): open source Kafka management UI
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY): usage terms and licence

---

← Previous: [Kozen Integration](https://github.com/kozen-labs/etl-mk/wiki/Kozen-Integration) | Next: [Agentic Mode](https://github.com/kozen-labs/etl-mk/wiki/Agentic) →
