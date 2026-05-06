# Configuration

All variables use the `KOZEN_ETL_` prefix. Pipeline direction is indicated by a secondary prefix: `MK_` (MongoDB → Kafka) or `KM_` (Kafka → MongoDB).

Each variable can also be supplied as a CLI flag — see [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI) for the flag names.

---

## MK pipeline — MongoDB → Kafka

| Variable | Required | Default | Description |
|---|---|---|---|
| `KOZEN_ETL_MK_SOURCE_URI` | yes | — | MongoDB connection string |
| `KOZEN_ETL_MK_SOURCE_DATABASE` | yes | — | Database to watch |
| `KOZEN_ETL_MK_SOURCE_COLLECTION` | yes | — | Collection to watch |
| `KOZEN_ETL_MK_DESTINATION_BROKERS` | yes | — | Comma-separated broker list (`broker1:9092,broker2:9092`) |
| `KOZEN_ETL_MK_DESTINATION_TOPIC` | yes | — | Kafka topic to publish to |
| `KOZEN_ETL_MK_DESTINATION_CLIENT_ID` | no | `etl-mk` | Kafka producer client ID |
| `KOZEN_ETL_MK_DESTINATION_SSL` | no | `false` | Set `true` to enable TLS for Kafka |
| `KOZEN_ETL_MK_DELEGATE_FILE` | yes* | — | Absolute path to the MK delegate file — **setting this variable enables the pipeline** |
| `KOZEN_ETL_MK_DELEGATE_KEY` | no | `etl-mk:delegate:source` | IoC registration key for the delegate |
| `KOZEN_ETL_MK_DLQ_TOPIC` | no | `<topic>-dlq` | Dead-letter Kafka topic |

\* Required only when the MK pipeline is active (i.e., when you want MongoDB → Kafka).

---

## KM pipeline — Kafka → MongoDB

| Variable | Required | Default | Description |
|---|---|---|---|
| `KOZEN_ETL_KM_SOURCE_BROKERS` | yes | — | Comma-separated broker list |
| `KOZEN_ETL_KM_SOURCE_TOPIC` | yes | — | Kafka topic to consume |
| `KOZEN_ETL_KM_SOURCE_GROUP_ID` | no | `etl-mk-group` | Consumer group ID |
| `KOZEN_ETL_KM_SOURCE_CLIENT_ID` | no | `etl-km` | Kafka consumer client ID |
| `KOZEN_ETL_KM_SOURCE_SSL` | no | `false` | Set `true` to enable TLS for Kafka |
| `KOZEN_ETL_KM_DESTINATION_URI` | yes | — | MongoDB connection string |
| `KOZEN_ETL_KM_DESTINATION_DATABASE` | yes | — | Database to write to |
| `KOZEN_ETL_KM_DESTINATION_COLLECTION` | yes | — | Collection to write to |
| `KOZEN_ETL_KM_DELEGATE_FILE` | yes* | — | Absolute path to the KM delegate file — **setting this variable enables the pipeline** |
| `KOZEN_ETL_KM_DELEGATE_KEY` | no | `etl-mk:delegate:destination` | IoC registration key for the delegate |
| `KOZEN_ETL_KM_DESTINATION_WRITE_MODE` | no | `insert` | `insert` or `upsert` (upserts on `_id`) |
| `KOZEN_ETL_KM_DLQ_TOPIC` | no | `<topic>-dlq` | Dead-letter Kafka topic |
| `KOZEN_ETL_KM_RETRY_ATTEMPTS` | no | `3` | Maximum retries before DLQ routing |
| `KOZEN_ETL_KM_RETRY_DELAY_MS` | no | `1000` | Initial backoff delay in ms; multiplied by attempt number |

\* Required only when the KM pipeline is active.

---

## Common

| Variable | Default | Description |
|---|---|---|
| `KOZEN_ETL_DELEGATE_TYPE` | auto | Override module format: `esm` or `cjs`. Auto-detected from file extension (`.mjs` → ESM, otherwise CJS). |
| `KOZEN_LOG_LEVEL` | `INFO` | Log verbosity: `DEBUG`, `INFO`, `WARN`, or `ERROR` |
| `KOZEN_LOG_TYPE` | `object` | Log output format: `object` (structured) or `json` |

---

## Environment file templates

Ready-to-use `.env` templates are in the `cfg/` directory (included in the npm package):

| Template | Use case |
|---|---|
| `cfg/env.mongo-to-kafka.example` | MK pipeline only |
| `cfg/env.kafka-to-mongo.example` | KM pipeline only |
| `cfg/env.bidirectional.example` | Both pipelines simultaneously |

Copy the appropriate template and fill in the real values:

```bash
cp node_modules/@kozen/etl-mk/cfg/env.bidirectional.example .env
```

---

## Which direction is active?

A pipeline direction is active **only when its delegate file variable is set**:

- Set `KOZEN_ETL_MK_DELEGATE_FILE` → MK pipeline runs.
- Set `KOZEN_ETL_KM_DELEGATE_FILE` → KM pipeline runs.
- Set both → bidirectional pipeline runs.
- Set neither → `etl:start` logs a warning and exits immediately.
