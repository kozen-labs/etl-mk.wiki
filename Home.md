# 🚀 Kozen ETL MongoDB - Kafka: Bidirectional Pipeline Module

Bi-directional MongoDB ↔ Kafka ETL pipeline module for the [Kozen](https://github.com/kozen-labs) framework.

Define one delegate file to run a single pipeline direction, or define both for a full
bidirectional pipeline. Each direction is an independent process controlled by its own
configuration.

---

## 🌟 Key Features

- **Bi-directional in one process**: MongoDB → Kafka (MK) and Kafka → MongoDB (KM) run concurrently, each controlled by an independent delegate
- **Delegate-driven transforms**: your code handles only the business logic; the module manages connections, retries, and delivery guarantees
- **At-least-once delivery**: the KM pipeline commits Kafka offsets only after a successful write or dead-letter routing; configurable retry with exponential backoff
- **IoC-native delegate loading**: ESM (`.mjs`) and CJS (`.cjs`) delegates are resolved through the Kozen container; the same delegate can be reused across modules
- **Built on `@kozen/trigger`**: reuses `ChangeStreamService` for the MK direction; no change stream reimplementation
- **Zero-boilerplate activation**: set a delegate file variable to enable a direction; omit it to disable; no mode flags required
- **Structured logging**: all output via Kozen `logger:service`; zero `console.log`; PII-safe at `INFO` level
- **Full TypeScript declarations**: `IEtlMongoToKafkaTools extends ITriggerTools`; all public types exported from the barrel

---

## ⚡ Why Use This?

Wiring MongoDB change streams to Kafka, or consuming Kafka messages into MongoDB, requires
setting up KafkaJS producers and consumers, MongoDB cursors, offset management, retry loops,
and dead-letter routing. All of that infrastructure must exist before writing a single line
of business logic.

Kozen ETL MongoDB - Kafka handles that infrastructure layer. Provide a delegate file that
transforms each event; the module manages connections, retries, and delivery guarantees.
Because delegates receive `tools.assistant` (the Kozen IoC container), they can compose
with `@kozen/secret`, `@kozen/iam-rectification`, and any other module in the ecosystem.

---

## 📦 Installation

```bash
npm install @kozen/etl-mk
```

Requires Node.js 18 or later. `kafkajs` is bundled as a runtime dependency. A Kafka
cluster and a MongoDB replica set or Atlas cluster are required at runtime.

Quick commands:

```bash
# Start (reads KOZEN_ETL_* from environment or --envFile)
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env

# Validate configuration without connecting
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:validate --envFile=.env

# Print full help
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:help
```

---

## 📚 References

| Page | Description |
|---|---|
| [Get Started](https://github.com/kozen-labs/etl-mk/wiki/Get-Started) | Installation and minimal working examples |
| [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration) | Full `KOZEN_ETL_*` variable reference and `.env` templates |
| [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI) | CLI actions, flags, and examples |
| [Delegate](https://github.com/kozen-labs/etl-mk/wiki/Delegate) | Writing MK and KM delegate handlers; error handling and DLQ |
| [API](https://github.com/kozen-labs/etl-mk/wiki/API) | Programmatic SDK: types and service classes |
| [Kozen Integration](https://github.com/kozen-labs/etl-mk/wiki/Kozen-Integration) | IoC tokens, module composition, delegate loading internals |
| [Deployment](https://github.com/kozen-labs/etl-mk/wiki/Deployment) | Docker Compose stack: Kafka, MongoDB replica set, and two independent ETL services, step-by-step tutorial |
| [Agentic Mode](https://github.com/kozen-labs/etl-mk/wiki/Agentic) | Using Kozen skills and AI agents in VS Code / Claude Code to scaffold pipelines and validate configurations |
| [Contributing Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY) | Licence, disclaimer, branch model, code standards |

**External resources:**

- [`@kozen/engine`](https://github.com/kozen-labs/engine/wiki): Kozen Task Execution Framework
- [`@kozen/trigger`](https://github.com/kozen-labs/trigger/wiki): self-hosted MongoDB change stream triggers
- [kozen-labs/agentic](https://github.com/kozen-labs/agentic): Kozen skills and AI agents for VS Code / Claude Code
- [npm: @kozen/etl-mk](https://www.npmjs.com/package/@kozen/etl-mk): package registry
- [GitHub repository](https://github.com/kozen-labs/etl-mk): source and issues
- [MongoDB Change Streams](https://www.mongodb.com/docs/manual/changeStreams/): official MongoDB documentation
- [kafkajs](https://github.com/tulios/kafkajs): Kafka client for Node.js

> This project is open source and distributed under the terms described in the
> [Contributing Policy and Usage Disclaimer](https://github.com/kozen-labs/etl-mk/wiki/POLICY).

---

← Previous: — | Next: [Get Started](https://github.com/kozen-labs/etl-mk/wiki/Get-Started) →
