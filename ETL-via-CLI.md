# ETL via CLI

The module is invoked through the Kozen engine CLI:

```bash
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:<action> [flags]
```

---

## Actions

| Action | Description |
|---|---|
| `etl:start` | Starts the configured pipeline direction(s) |
| `etl:validate` | Validates configuration without connecting to any service |
| `etl:help` | Prints inline help text |

---

## CLI flags

Every environment variable has an equivalent CLI flag. Flags take precedence over environment variables.

### MK pipeline flags (MongoDB → Kafka)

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

### KM pipeline flags (Kafka → MongoDB)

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

### Common flags

| Flag | Env var |
|---|---|
| `--delegateType=<esm\|cjs>` | `KOZEN_ETL_DELEGATE_TYPE` |
| `--envFile=<path>` | — (Kozen engine built-in) |

---

## Examples

```bash
# MK only — inline flags
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:start \
  --mk.source.uri="mongodb+srv://user:pass@cluster/db" \
  --mk.source.database=mydb \
  --mk.source.collection=orders \
  --mk.destination.brokers=broker1:9092 \
  --mk.destination.topic=orders.events \
  --mk.delegateFile=/app/delegates/orders.mjs

# KM only — via .env file
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:start --envFile=.env

# Bidirectional — both KOZEN_ETL_MK_* and KOZEN_ETL_KM_* in .env
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:start --envFile=.env

# Validate only
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:validate --envFile=.env

# Help
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:help
```

---

## Error handling and exit codes

`etl:validate` exits with a non-zero code and prints the list of missing variables when any required configuration is absent. `etl:start` logs an error and returns `{ await: false }` on failure, which causes the Kozen engine to exit cleanly.

Dead-letter and retry behaviour is described in the [Delegate](https://github.com/kozen-labs/etl-mk/wiki/Delegate) page.
