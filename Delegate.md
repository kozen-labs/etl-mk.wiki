# Delegate Pattern

A delegate is a plain JavaScript or TypeScript module that contains the transform logic for a pipeline. The pipeline loads the delegate at startup via the Kozen IoC container and dispatches each event or message to the appropriate handler.

---

## MK delegate — MongoDB → Kafka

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

`insert`, `update`, `replace`, `delete`, `drop`, `rename`, `dropDatabase`, `invalidate`, `createIndexes`, `dropIndexes`

Use `on` or `default` as a catch-all handler that receives every operation type for which no specific handler is exported.

### MK tools

The second argument to each handler is a `tools` object with the following methods:

| Method | Description |
|---|---|
| `tools.setMessageKey(key)` | Overrides the Kafka message key for this event |
| `tools.setMessageHeaders(headers)` | Adds custom Kafka message headers (`Record<string, string>`) |
| `tools.db` | Live `Db` instance for the source MongoDB database |
| `tools.collection` | Live `Collection` instance for the source collection |
| `tools.dbName` | Source database name |
| `tools.collectionName` | Source collection name |
| `tools.flow` | Flow ID — carry this through any custom logs for traceability |
| `tools.assistant` | Kozen IoC container — use to resolve other registered services |

---

## KM delegate — Kafka → MongoDB

Export a `message`, `on`, or `default` function. The return value is written to the MongoDB collection. Return `null` or `undefined` to skip the write.

```javascript
// delegates/archive.mjs

export async function message(msg, tools) {
  return {
    ...msg,
    archivedAt: new Date(),
    source: tools.collectionName
  };
}
```

### KM tools

| Field | Description |
|---|---|
| `tools.db` | Live `Db` instance for the destination MongoDB database |
| `tools.collection` | Live `Collection` instance for the destination collection |
| `tools.dbName` | Destination database name |
| `tools.collectionName` | Destination collection name |
| `tools.flow` | Flow ID |
| `tools.assistant` | Kozen IoC container |

---

## Module format

| Extension | Format |
|---|---|
| `.mjs` | ESM (`import`/`export`) — auto-detected |
| `.cjs` | CommonJS (`require`/`module.exports`) — auto-detected |
| `.js` | CJS by default; set `KOZEN_ETL_DELEGATE_TYPE=esm` to override |

---

## Error handling and dead-letter routing

When a delegate throws or a MongoDB write fails, the pipeline retries up to `KOZEN_ETL_KM_RETRY_ATTEMPTS` times (default 3) with exponential backoff (`retryDelayMs × attempt`). After all retries are exhausted, the failed message is routed to the dead-letter Kafka topic and the offset is committed, ensuring at-least-once delivery.

The dead-letter record shape:

```json
{
  "originalMessage": { /* the raw Kafka message */ },
  "error": "Error message",
  "flow": "abc-123",
  "timestamp": "2025-05-05T12:00:00.000Z"
}
```

For the MK pipeline, failed payloads use `originalPayload` instead of `originalMessage`.

The `flow` field in every dead-letter record matches the corresponding log entries, enabling end-to-end traceability.
