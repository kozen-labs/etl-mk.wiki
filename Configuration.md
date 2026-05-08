# 🔧 Configuration

All variables use the `KOZEN_ETL_` prefix. Pipeline direction is indicated by a secondary
prefix: `MK_` (MongoDB → Kafka) or `KM_` (Kafka → MongoDB).

**Priority order:** CLI flag → environment variable (or `.env` file via `--envFile`) → default value.

Each variable also has an equivalent CLI flag. See [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI) for the flag names.
For engine-level variables (`KOZEN_LOG_LEVEL`, `KOZEN_STACK`, etc.), see the [Kozen Engine wiki](https://github.com/kozen-labs/engine/wiki).

---

## ⚙️ MK pipeline: MongoDB → Kafka

| Variable | Required | Default | Description |
|---|---|---|---|
| `KOZEN_ETL_MK_SOURCE_URI` | yes | — | MongoDB connection string |
| `KOZEN_ETL_MK_SOURCE_DATABASE` | yes | — | Database to watch |
| `KOZEN_ETL_MK_SOURCE_COLLECTION` | yes | — | Collection to watch |
| `KOZEN_ETL_MK_DESTINATION_BROKERS` | yes | — | Comma-separated broker list (`broker1:9092,broker2:9092`) |
| `KOZEN_ETL_MK_DESTINATION_TOPIC` | yes | — | Kafka topic to publish to |
| `KOZEN_ETL_MK_DESTINATION_CLIENT_ID` | no | `etl-mk` | Kafka producer client ID |
| `KOZEN_ETL_MK_DESTINATION_SSL` | no | `false` | Set `true` to enable TLS for Kafka |
| `KOZEN_ETL_MK_DELEGATE_FILE` | yes* | — | Absolute path to the MK delegate file. **Setting this variable enables the pipeline.** |
| `KOZEN_ETL_MK_DELEGATE_KEY` | no | `etl-mk:delegate:source` | IoC registration key for the delegate |
| `KOZEN_ETL_MK_DLQ_TOPIC` | no | `<topic>-dlq` | Dead-letter Kafka topic |

\* Required only when the MK pipeline is active.

---

## ⚙️ KM pipeline: Kafka → MongoDB

| Variable | Required | Default | Description |
|---|---|---|---|
| `KOZEN_ETL_KM_SOURCE_BROKERS` | yes | — | Comma-separated broker list |
| `KOZEN_ETL_KM_SOURCE_TOPIC` | yes | — | Kafka topic to consume |
| `KOZEN_ETL_KM_SOURCE_GROUP_ID` | no | `etl-mk-group` | Consumer group ID |
| `KOZEN_ETL_KM_SOURCE_CLIENT_ID` | no | `etl-km` | Kafka consumer client ID |
| `KOZEN_ETL_KM_SOURCE_SSL` | no | `false` | Set `true` to enable TLS for Kafka |
| `KOZEN_ETL_KM_SOURCE_SESSION_TIMEOUT` | no | `60000` | Consumer session timeout in ms. Increase when message processing + retries can exceed 60 s. |
| `KOZEN_ETL_KM_SOURCE_HEARTBEAT_INTERVAL` | no | `5000` | Heartbeat interval in ms. Must be lower than `SESSION_TIMEOUT`. |
| `KOZEN_ETL_KM_SOURCE_FROM_BEGINNING` | no | `true` | Set `false` to start from the latest available offset instead of replaying from the beginning. |
| `KOZEN_ETL_KM_SOURCE_AUTO_COMMIT` | no | `false` | Set `true` to let KafkaJS commit offsets automatically. **Disables the at-least-once delivery guarantee.** |
| `KOZEN_ETL_KM_DESTINATION_URI` | yes | — | MongoDB connection string |
| `KOZEN_ETL_KM_DESTINATION_DATABASE` | yes | — | Database to write to |
| `KOZEN_ETL_KM_DESTINATION_COLLECTION` | yes | — | Collection to write to |
| `KOZEN_ETL_KM_DELEGATE_FILE` | yes* | — | Absolute path to the KM delegate file. **Setting this variable enables the pipeline.** |
| `KOZEN_ETL_KM_DELEGATE_KEY` | no | `etl-mk:delegate:destination` | IoC registration key for the delegate |
| `KOZEN_ETL_KM_DESTINATION_WRITE_MODE` | no | `insert` | `insert` or `upsert` (upserts on `_id`) |
| `KOZEN_ETL_KM_DLQ_TOPIC` | no | `<topic>-dlq` | Dead-letter Kafka topic |
| `KOZEN_ETL_KM_RETRY_ATTEMPTS` | no | `3` | Maximum retries before DLQ routing |
| `KOZEN_ETL_KM_RETRY_DELAY_MS` | no | `1000` | Initial backoff delay in ms; multiplied by attempt number |

\* Required only when the KM pipeline is active.

---

## ⚙️ Common variables

| Variable | Default | Description |
|---|---|---|
| `KOZEN_ETL_DELEGATE_TYPE` | auto | Override module format: `esm` or `cjs`. Auto-detected from file extension (`.mjs` → ESM, otherwise CJS). |
| `KOZEN_LOG_LEVEL` | `INFO` | Log verbosity: `DEBUG`, `INFO`, `WARN`, or `ERROR` |
| `KOZEN_LOG_TYPE` | `object` | Log output format: `object` (structured) or `json` |

---

## 📝 Environment file templates

Ready-to-use `.env` templates are included in the npm package under `cfg/`:

| Template | Use case |
|---|---|
| `cfg/env.mongo-to-kafka.example` | MK pipeline only |
| `cfg/env.kafka-to-mongo.example` | KM pipeline only |
| `cfg/env.bidirectional.example` | Both pipelines simultaneously |

Copy and edit:

```bash
cp node_modules/@kozen/etl-mk/cfg/env.bidirectional.example .env
# fill in connection strings and delegate paths
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start --envFile=.env
```

---

## 🔧 Which direction is active?

A pipeline direction is active **only when its delegate file variable is set**:

- Set `KOZEN_ETL_MK_DELEGATE_FILE` → MK pipeline runs.
- Set `KOZEN_ETL_KM_DELEGATE_FILE` → KM pipeline runs.
- Set both → bidirectional pipeline runs.
- Set neither → `etl-mk:start` logs a warning and exits immediately.

---

## 🔐 Security notes

- Store connection strings in environment variables or a secret manager. Never commit them to source code.
- Use `mongodb+srv://` URIs with TLS, or append `?tls=true` to standard URIs.
- Set `KOZEN_ETL_MK_DESTINATION_SSL=true` and `KOZEN_ETL_KM_SOURCE_SSL=true` in production.
- Use `@kozen/secret` to inject credentials via the Kozen IoC container for zero-cleartext pipelines.
- Never commit `.env` files to version control.

---

## 📚 References

- [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI): CLI flag names for all variables
- [Kozen Engine: Configuration](https://github.com/kozen-labs/engine/wiki): engine-level variables
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY): usage terms and licence

---

← Previous: [Get Started](https://github.com/kozen-labs/etl-mk/wiki/Get-Started) | Next: [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI) →
