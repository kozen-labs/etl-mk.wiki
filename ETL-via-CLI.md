# 🧑‍💻 ETL via CLI

The module is invoked through the Kozen engine CLI:

```bash
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:<action> [flags]
```

---

## ⚡ Actions

| Action | Description |
|---|---|
| `etl-mk:start` | Starts the configured pipeline direction(s) |
| `etl-mk:validate` | Validates configuration without connecting to any service |
| `etl-mk:help` | Prints inline help text with all flags and environment variables |

---

## ⚙️ MK pipeline flags: MongoDB → Kafka

| Flag | Env var | Default |
|---|---|---|
| `--mk.source.uri=<uri>` | `KOZEN_ETL_MK_SOURCE_URI` | required |
| `--mk.source.database=<name>` | `KOZEN_ETL_MK_SOURCE_DATABASE` | required |
| `--mk.source.collection=<name>` | `KOZEN_ETL_MK_SOURCE_COLLECTION` | required |
| `--mk.destination.brokers=<list>` | `KOZEN_ETL_MK_DESTINATION_BROKERS` | required |
| `--mk.destination.topic=<name>` | `KOZEN_ETL_MK_DESTINATION_TOPIC` | required |
| `--mk.destination.clientId=<id>` | `KOZEN_ETL_MK_DESTINATION_CLIENT_ID` | `etl-mk` |
| `--mk.destination.ssl=<bool>` | `KOZEN_ETL_MK_DESTINATION_SSL` | `false` |
| `--mk.delegateFile=<path>` | `KOZEN_ETL_MK_DELEGATE_FILE` | — |
| `--mk.delegateKey=<key>` | `KOZEN_ETL_MK_DELEGATE_KEY` | `etl-mk:delegate:source` |
| `--mk.dlqTopic=<topic>` | `KOZEN_ETL_MK_DLQ_TOPIC` | `<topic>-dlq` |

---

## ⚙️ KM pipeline flags: Kafka → MongoDB

| Flag | Env var | Default |
|---|---|---|
| `--km.source.brokers=<list>` | `KOZEN_ETL_KM_SOURCE_BROKERS` | required |
| `--km.source.topic=<name>` | `KOZEN_ETL_KM_SOURCE_TOPIC` | required |
| `--km.source.groupId=<id>` | `KOZEN_ETL_KM_SOURCE_GROUP_ID` | `etl-mk-group` |
| `--km.source.clientId=<id>` | `KOZEN_ETL_KM_SOURCE_CLIENT_ID` | `etl-km` |
| `--km.source.ssl=<bool>` | `KOZEN_ETL_KM_SOURCE_SSL` | `false` |
| `--km.destination.uri=<uri>` | `KOZEN_ETL_KM_DESTINATION_URI` | required |
| `--km.destination.database=<name>` | `KOZEN_ETL_KM_DESTINATION_DATABASE` | required |
| `--km.destination.collection=<name>` | `KOZEN_ETL_KM_DESTINATION_COLLECTION` | required |
| `--km.delegateFile=<path>` | `KOZEN_ETL_KM_DELEGATE_FILE` | — |
| `--km.delegateKey=<key>` | `KOZEN_ETL_KM_DELEGATE_KEY` | `etl-mk:delegate:destination` |
| `--km.writeMode=<insert\|upsert>` | `KOZEN_ETL_KM_DESTINATION_WRITE_MODE` | `insert` |
| `--km.dlqTopic=<topic>` | `KOZEN_ETL_KM_DLQ_TOPIC` | `<topic>-dlq` |
| `--km.retryAttempts=<n>` | `KOZEN_ETL_KM_RETRY_ATTEMPTS` | `3` |
| `--km.retryDelayMs=<ms>` | `KOZEN_ETL_KM_RETRY_DELAY_MS` | `1000` |

---

## ⚙️ Common flags

| Flag | Env var | Notes |
|---|---|---|
| `--delegateType=<esm\|cjs>` | `KOZEN_ETL_DELEGATE_TYPE` | Overrides auto-detection from file extension |
| `--envFile=<path>` | — | Kozen engine built-in; loads the file as environment variables |

---

## 🚀 Examples

```bash
# MK only — via inline flags
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start \
  --mk.source.uri="mongodb+srv://appUser:secret@cluster.mongodb.net/" \
  --mk.source.database=mydb \
  --mk.source.collection=orders \
  --mk.destination.brokers=broker1:9092 \
  --mk.destination.topic=orders.events \
  --mk.delegateFile=/app/delegates/orders.mjs

# KM only — via .env file
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env

# Bidirectional — both KOZEN_ETL_MK_* and KOZEN_ETL_KM_* in .env
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env

# Validate configuration without starting
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:validate --envFile=.env

# Print full inline help
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:help
```

---

## ❌ Error handling and exit codes

`etl-mk:validate` throws and logs the list of missing variables when any required configuration
is absent, causing the Kozen engine to exit with a non-zero code.

`etl-mk:start` logs an error and returns `{ await: false }` on failure, which causes the engine
to exit cleanly. Check `KOZEN_LOG_LEVEL=DEBUG` for full error details.

Dead-letter and retry behaviour are described in the [Delegate](https://github.com/kozen-labs/etl-mk/wiki/Delegate) page.

---

## 📚 References

- [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration): full environment variable reference
- [Delegate](https://github.com/kozen-labs/etl-mk/wiki/Delegate): writing handlers and DLQ behaviour
- [Kozen Engine Wiki](https://github.com/kozen-labs/engine/wiki): `--moduleLoad`, `--envFile`, and engine flags
- [Agentic Mode](https://github.com/kozen-labs/etl-mk/wiki/Agentic): use the `kozen-etl-mk` skill in Claude Code to generate CLI invocations and validate configurations
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY): usage terms and licence

---

← Previous: [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration) | Next: [Delegate](https://github.com/kozen-labs/etl-mk/wiki/Delegate) →
