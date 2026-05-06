# @kozen/etl-mk

> **Disclaimer:** This wiki was generated from the source code and project configuration as of v1.0.0. Treat it as a starting point. Before publishing, review each page for accuracy and update any section that has changed.

Bi-directional MongoDB ↔ Kafka ETL pipeline module for the [Kozen](https://github.com/kozen-labs) framework.

Define one delegate file to run a single pipeline direction, or define both for a full bidirectional pipeline. Each direction is an independent process controlled by its own configuration.

---

## How it works

```
MongoDB change stream ──► MK delegate ──► Kafka topic
Kafka topic ──────────► KM delegate ──► MongoDB collection
```

A **delegate** is a plain `.mjs` or `.cjs` file that exports handler functions. The pipeline loads the delegate at startup and calls the appropriate handler for each event. Handlers return the transformed payload, or `null`/`undefined` to skip.

The MK direction uses `@kozen/trigger`'s `ChangeStreamService` under the hood. The KM direction implements at-least-once delivery with configurable retry and dead-letter routing.

---

## Pages

| Page | Description |
|---|---|
| [Get Started](https://github.com/kozen-labs/etl-mk/wiki/Get-Started) | Installation and minimal working examples |
| [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration) | Full `KOZEN_ETL_*` variable reference and `.env` templates |
| [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI) | CLI actions, flags, and examples |
| [Delegate](https://github.com/kozen-labs/etl-mk/wiki/Delegate) | Writing MK and KM delegate handlers; error handling and DLQ |
| [API](https://github.com/kozen-labs/etl-mk/wiki/API) | Programmatic SDK — types and service classes |
| [Kozen Integration](https://github.com/kozen-labs/etl-mk/wiki/Kozen-Integration) | IoC tokens, module composition, delegate loading internals |
| [Contributing Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY) | Branch model, PR requirements, code standards |

---

## Quick reference

```bash
# Install
npm install @kozen/etl-mk

# Start (reads KOZEN_ETL_* from environment or --envFile)
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:start --envFile=.env

# Validate configuration without connecting
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:validate --envFile=.env

# Print full help
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:help
```

---

## Requirements

- Node.js 18 or later
- Kafka cluster accessible from the runtime environment
- MongoDB replica set or Atlas cluster (change streams require replica set)

---

## Related

- [`@kozen/engine`](https://github.com/kozen-labs/engine) — Kozen Task Execution Framework
- [`@kozen/trigger`](https://github.com/mongodb-industry-solutions/kozen-trigger) — self-hosted MongoDB change stream triggers
- [MongoDB Change Streams](https://www.mongodb.com/docs/manual/changeStreams/)
- [kafkajs](https://github.com/tulios/kafkajs) — Kafka client for Node.js
