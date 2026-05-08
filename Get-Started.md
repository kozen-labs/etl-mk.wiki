# 🚀 Get Started

---

## 🔧 Prerequisites

- **Node.js 18 or later**: required by the Kozen engine and `@kozen/etl-mk`
- **`@kozen/engine`** installed in your project (peer dependency)
- **Kafka cluster** reachable from your environment (local or remote)
- **MongoDB replica set or Atlas cluster**: required for change streams (MK pipeline)

---

## 🚀 Simple Demo: Step by Step

Follow these steps to install, configure, and run your first ETL pipeline.

### 📥 1. Install

Install the module and verify the CLI is available.

```bash
npm install @kozen/etl-mk
```

Check that the module is recognised by the Kozen engine:

```bash
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:help
```

**Note:** `@kozen/engine` is a peer dependency and must already be installed in your project
or available globally. If you see `Cannot find module '@kozen/engine'`, run
`npm install @kozen/engine` first.

### 🤖 2. Create a delegate file

A delegate is a plain `.mjs` or `.cjs` file that contains your transform logic.
For MongoDB → Kafka (MK pipeline), export functions named after the
[MongoDB change stream operation types](https://www.mongodb.com/docs/manual/reference/change-events/)
you want to handle:

```javascript
// delegates/orders.mjs
export async function insert(change, tools) {
  return {
    id:     change.fullDocument._id.toString(),
    status: change.fullDocument.status,
    ts:     new Date().toISOString()
  };
}

export async function update(change, tools) {
  if (!change.updateDescription?.updatedFields?.status) return null;
  return {
    id:     change.documentKey._id.toString(),
    status: change.updateDescription.updatedFields.status
  };
}
```

For Kafka → MongoDB (KM pipeline), export a `message`, `on`, or `default` function:

```javascript
// delegates/archive.mjs
export async function message(msg, tools) {
  return { ...msg, archivedAt: new Date(), source: tools.collectionName };
}
```

**Note:** Return `null` or `undefined` from any handler to skip that event. Omit
handlers for operation types you do not care about; they are silently skipped.

### 📝 3. Create an environment file

Copy a ready-made template and fill in your connection details:

```bash
cp node_modules/@kozen/etl-mk/cfg/env.bidirectional.example .env
```

Edit `.env` with real values. Minimum for a MK-only pipeline:

```bash
# .env — MongoDB → Kafka (MK pipeline)
KOZEN_ETL_MK_SOURCE_URI=mongodb+srv://appUser:secret@cluster.mongodb.net/
KOZEN_ETL_MK_SOURCE_DATABASE=mydb
KOZEN_ETL_MK_SOURCE_COLLECTION=orders
KOZEN_ETL_MK_DESTINATION_BROKERS=broker1:9092,broker2:9092
KOZEN_ETL_MK_DESTINATION_TOPIC=orders.events
KOZEN_ETL_MK_DELEGATE_FILE=/app/delegates/orders.mjs

KOZEN_LOG_LEVEL=INFO
KOZEN_LOG_TYPE=object
```

**Note:** Templates for each direction are in `cfg/`: `env.mongo-to-kafka.example`,
`env.kafka-to-mongo.example`, and `env.bidirectional.example`. If you prefer, export
the variables at the OS level; the `--envFile` flag is then not required.
For the full variable reference, see [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration).

### ✅ 4. Validate configuration

Confirm all required variables are set before starting:

```bash
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:validate --envFile=.env
```

Expected output on success:

```
{ level: 'INFO', src: 'EtlMk:EtlCLIController:validate', message: 'Configuration valid', data: { mk: true, km: false } }
```

**Note:** `etl-mk:validate` checks configuration completeness only; it does not connect to
Kafka or MongoDB. If connectivity testing is required, start the pipeline and observe the
first log lines.

### 🧑‍💻 5. Start the pipeline

```bash
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env
```

**Note:** Include `--envFile=.env` only when loading variables from a local file. If all
`KOZEN_ETL_*` variables are already in the environment, the flag is not required.

### 🔍 6. Observe logs

On a successful MK start you will see:

```
{ level: 'INFO', src: 'EtlMk:KafkaProducer:connect',    message: 'Kafka producer connected',  data: { brokers: ['broker1:9092'], clientId: 'etl-mk' } }
{ level: 'INFO', src: 'EtlMk:MongoToKafka:start',       message: 'Change stream opened',      data: { database: 'mydb', collection: 'orders' } }
```

When a document is inserted into `orders`:

```
{ level: 'INFO', src: 'EtlMk:MongoToKafka:onChange', message: 'Event published', data: { operationType: 'insert', topic: 'orders.events', durationMs: 12 } }
```

**Note:** Set `KOZEN_LOG_LEVEL=DEBUG` to see full document payloads in the logs. Keep
`INFO` in production to avoid logging PII.

---

---

## 🤖 Working in VS Code or Claude Code?

If you use an AI-powered editor such as **VS Code with Claude Code** or **Cursor**, you can
load the Kozen agentic skills to give the assistant accurate, up-to-date knowledge of
`@kozen/etl-mk` — including every env var, delegate pattern, and deployment best practice.

```bash
# Copy the etl-mk skill into your project
git clone https://github.com/kozen-labs/agentic /tmp/kozen-agentic
cp -r /tmp/kozen-agentic/.agents/skills/kozen-etl-mk .claude/skills/
```

Then activate the skill in the Claude Code panel and describe what you need in plain language:

```
/kozen-etl-mk

Generate a demo that watches the `orders` collection and publishes approved orders to Kafka.
Run it as two separate Docker services, one per pipeline direction.
```

The assistant will generate the delegate files, env files, Dockerfile, and docker-compose
service blocks — validated against the module's actual API. See
[Agentic Mode](https://github.com/kozen-labs/etl-mk/wiki/Agentic) for the full guide.

---

## 📚 References

- [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration): full variable reference
- [Delegate pattern](https://github.com/kozen-labs/etl-mk/wiki/Delegate): writing transform handlers
- [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI): all CLI flags and actions
- [Deployment](https://github.com/kozen-labs/etl-mk/wiki/Deployment): Docker Compose two-service tutorial
- [Agentic Mode](https://github.com/kozen-labs/etl-mk/wiki/Agentic): AI-assisted development with Kozen skills
- [kozen-labs/agentic](https://github.com/kozen-labs/agentic): public skills repository
- [Kozen Engine Wiki](https://github.com/kozen-labs/engine/wiki): framework documentation
- [MongoDB Change Streams](https://www.mongodb.com/docs/manual/changeStreams/): official MongoDB documentation
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY): usage terms and licence

---

← Previous: [Home](https://github.com/kozen-labs/etl-mk/wiki) | Next: [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration) →
