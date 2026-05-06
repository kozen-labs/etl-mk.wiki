# 🧠 Delegate Pattern

A delegate is a plain JavaScript or TypeScript module that contains the transform logic for
a pipeline. The pipeline loads the delegate at startup via the Kozen IoC container and
dispatches each event or message to the appropriate handler.

---

## 🧠 MK delegate — MongoDB → Kafka

Export named functions matching [MongoDB change stream operation types](https://www.mongodb.com/docs/manual/reference/change-events/). The return value becomes the Kafka message payload. Return `null` or `undefined` to skip publishing for that event.

```javascript
// delegates/orders.mjs

export async function insert(change, tools) {
  return {
    id:     change.fullDocument._id.toString(),
    status: change.fullDocument.status
  };
}

export async function update(change, tools) {
  // Skip updates that don't touch the status field
  if (!change.updateDescription?.updatedFields?.status) return null;
  return {
    id:     change.documentKey._id.toString(),
    status: change.updateDescription.updatedFields.status
  };
}

// Omit handlers for operation types you don't care about (delete, replace, etc.)
```

### Available operation types

`insert`, `update`, `replace`, `delete`, `drop`, `rename`, `dropDatabase`, `invalidate`,
`createIndexes`, `dropIndexes`

Use `on` or `default` as a catch-all handler that receives every operation type for which
no specific handler is exported.

### MK tools

The second argument to each handler is a `tools` object (`IEtlMongoToKafkaTools`):

| Field / Method | Type | Description |
|---|---|---|
| `tools.setMessageKey(key)` | `(key: string) => void` | Overrides the Kafka message key for this event (default: `documentKey._id`) |
| `tools.setMessageHeaders(headers)` | `(h: Record<string, string>) => void` | Adds custom Kafka message headers |
| `tools.db` | `Db` | Live `Db` instance for the source MongoDB database |
| `tools.collection` | `Collection` | Live `Collection` instance for the source collection |
| `tools.dbName` | `string` | Source database name |
| `tools.collectionName` | `string` | Source collection name |
| `tools.flow` | `string` | Flow ID — carry this through any custom logs for traceability |
| `tools.assistant` | `IIoC` | Kozen IoC container — use to resolve other registered services |

---

## 🧠 KM delegate — Kafka → MongoDB

Export a `message`, `on`, or `default` function. The return value is written to the MongoDB
collection. Return `null` or `undefined` to skip the write.

Handler selection order: `message` → `on` → `default`. First match wins.

```javascript
// delegates/archive.mjs

export async function message(msg, tools) {
  return {
    ...msg,
    archivedAt: new Date(),
    source:     tools.collectionName
  };
}
```

### KM tools

The second argument to each handler is an `ITriggerTools` object:

| Field | Type | Description |
|---|---|---|
| `tools.db` | `Db` | Live `Db` instance for the destination MongoDB database |
| `tools.collection` | `Collection` | Live `Collection` instance for the destination collection |
| `tools.dbName` | `string` | Destination database name |
| `tools.collectionName` | `string` | Destination collection name |
| `tools.flow` | `string` | Flow ID |
| `tools.assistant` | `IIoC` | Kozen IoC container |

---

## 🔧 Module format

| Extension | Format detected |
|---|---|
| `.mjs` | ESM (`import`/`export`) — auto-detected |
| `.cjs` | CommonJS (`require`/`module.exports`) — auto-detected |
| `.js` | CJS by default; set `KOZEN_ETL_DELEGATE_TYPE=esm` to override |

**Note:** Set `KOZEN_ETL_DELEGATE_TYPE=esm` when your `.js` delegate uses ES module syntax
(`export`). Auto-detection reads only the file extension, not the file content.

---

## ❌ Error handling and dead-letter routing

### MK pipeline (MongoDB → Kafka)

When a delegate throws or the Kafka producer fails, the event is routed to the dead-letter
Kafka topic (`KOZEN_ETL_MK_DLQ_TOPIC`, default `<topic>-dlq`) without retry. The change
stream cursor continues processing the next event.

DLQ record shape:

```json
{
  "originalPayload": { "operationType": "insert", "fullDocument": { ... } },
  "error": "Producer send failed",
  "flow": "a1b2-c3d4",
  "timestamp": "2026-05-06T10:00:00.000Z"
}
```

### KM pipeline (Kafka → MongoDB)

When a delegate throws or a MongoDB write fails, the pipeline retries up to
`KOZEN_ETL_KM_RETRY_ATTEMPTS` times (default 3) with exponential backoff
(`retryDelayMs × attempt`). After all retries are exhausted, the message is routed to the
dead-letter Kafka topic and the offset is committed.

The Kafka offset is committed **only after** a successful write or DLQ routing — this
ensures at-least-once delivery.

DLQ record shape:

```json
{
  "originalMessage": { "id": "order-123", "status": "confirmed" },
  "error": "MongoServerError: connection timeout",
  "flow": "e5f6-g7h8",
  "timestamp": "2026-05-06T10:01:00.000Z"
}
```

The `flow` field in every DLQ record matches the corresponding log entries for end-to-end
traceability.

---

## 📚 References

- [MongoDB Change Events](https://www.mongodb.com/docs/manual/reference/change-events/) — full operation type reference
- [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration) — DLQ topic and retry variables
- [API Reference](https://github.com/kozen-labs/etl-mk/wiki/API) — `IEtlMongoToKafkaTools` and `IKafkaDelegate` types
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY) — usage terms and licence

---

← Previous: [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI) | Next: [API](https://github.com/kozen-labs/etl-mk/wiki/API) →
