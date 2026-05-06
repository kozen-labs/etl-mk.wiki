# ⚙️ API Reference

`@kozen/etl-mk` exposes a programmatic SDK via its barrel export. Import any combination
of services and types directly to compose your own pipeline logic.

```typescript
import {
  EtlModule,
  EtlPipelineService,
  MongoToKafkaService,
  KafkaToMongoService,
  KafkaProducerService,
  KafkaConsumerService,
  MongoWriterService,
  DelegateLoaderService,
  EtlCLIController
} from '@kozen/etl-mk';

import type {
  IEtlOptions,
  IMongoConfig,
  IKafkaConfig,
  IMongoToKafkaConfig,
  IKafkaToMongoConfig,
  IEtlMongoToKafkaTools,
  IKafkaDelegate
} from '@kozen/etl-mk';
```

---

## 🏭 Types

### `IMongoConfig`

```typescript
interface IMongoConfig {
  uri:        string;
  database:   string;
  collection: string;
}
```

### `IKafkaConfig`

```typescript
interface IKafkaConfig {
  brokers:   string[];
  topic:     string;
  groupId?:  string;   // default: 'etl-mk-group' (KM only)
  clientId?: string;   // default: 'etl-mk' or 'etl-km'
  ssl?:      boolean;  // default: false
}
```

### `IMongoToKafkaConfig`

```typescript
interface IMongoToKafkaConfig {
  source:      IMongoConfig;
  destination: IKafkaConfig;
  delegate?:   IDependency;  // presence enables the MK pipeline
  dlqTopic?:   string;       // default: '<destination.topic>-dlq'
}
```

### `IKafkaToMongoConfig`

```typescript
interface IKafkaToMongoConfig {
  source:         IKafkaConfig;
  destination:    IMongoConfig;
  delegate?:      IDependency;          // presence enables the KM pipeline
  writeMode?:     'insert' | 'upsert'; // default: 'insert'
  dlqTopic?:      string;              // default: '<source.topic>-dlq'
  retryAttempts?: number;              // default: 3
  retryDelayMs?:  number;              // default: 1000
}
```

### `IEtlOptions`

```typescript
interface IEtlOptions {
  flow?: string;
  mk?:   IMongoToKafkaConfig;  // omit to disable MK pipeline
  km?:   IKafkaToMongoConfig;  // omit to disable KM pipeline
}
```

### `IEtlMongoToKafkaTools`

Extends `ITriggerTools` from `@kozen/trigger`. Adds two methods for controlling the Kafka
message before it is published:

```typescript
interface IEtlMongoToKafkaTools extends ITriggerTools {
  setMessageKey(key: string): void;
  setMessageHeaders(headers: Record<string, string>): void;
}
```

### `IKafkaDelegate`

Handler interface for the KM pipeline. Handler selection: `message` → `on` → `default`.

```typescript
interface IKafkaDelegate {
  message?: (msg: unknown, tools?: ITriggerTools) => Promise<unknown> | unknown;
  on?:      (msg: unknown, tools?: ITriggerTools) => Promise<unknown> | unknown;
  default?: (msg: unknown, tools?: ITriggerTools) => Promise<unknown> | unknown;
}
```

---

## 🏭 EtlPipelineService

Orchestrates MK and KM pipelines concurrently. A missing `delegate` silently skips that
direction.

### `start(options: IEtlOptions): Promise<{ await: boolean }>`

Runs `MongoToKafkaService.start()` and `KafkaToMongoService.start()` concurrently for
whichever directions have a delegate configured.

- Returns `{ await: true }` when at least one pipeline started.
- Returns `{ await: false }` when neither direction has a delegate — the process exits.

```typescript
const pipeline = ioc.resolveSync<EtlPipelineService>('etl-mk:pipeline');
const result   = await pipeline.start(options);
// result.await === true  → pipeline is running
// result.await === false → no active delegate; process exits
```

---

## 🏭 MongoToKafkaService

MongoDB change stream consumer that transforms events and publishes them to Kafka.
Extends `ChangeStreamService` from `@kozen/trigger`.

| Method | Signature | Description |
|---|---|---|
| `start` | `(options: IEtlOptions) => Promise<void>` | Connects the Kafka producer then opens the change stream cursor |
| `onChange` | `(change, delegate?, tools?) => Promise<void>` | Override hook — captures handler return value as Kafka payload |
| `stop` | `() => Promise<void>` | Disconnects the producer and closes the cursor |

---

## 🏭 KafkaToMongoService

Kafka consumer that writes transformed messages to MongoDB with retry and DLQ routing.

| Method | Signature | Description |
|---|---|---|
| `start` | `(options: IEtlOptions) => Promise<void>` | Resolves delegate via IoC, connects consumer and writer, enters message loop |
| `onMessage` | `(payload, delegate, tools, km) => Promise<void>` | Retry-then-DLQ loop; commits offset after success or DLQ |
| `stop` | `() => Promise<void>` | Disconnects the Kafka consumer and MongoDB writer |

---

## 🏭 KafkaProducerService

Manages a single KafkaJS producer connection. Use `lifetime: 'transient'` in IoC — one
instance per pipeline run.

| Method | Signature | Description |
|---|---|---|
| `connect` | `(brokers: string[], clientId: string, ssl?: boolean) => Promise<void>` | Creates and connects the KafkaJS producer |
| `publish` | `(topic: string, key: string, value: unknown, headers?: Record<string, string>) => Promise<void>` | Publishes a single JSON-serialised message |
| `publishDLQ` | `(dlqTopic: string, payload: unknown) => Promise<void>` | Routes a failed payload to the dead-letter topic |
| `disconnect` | `() => Promise<void>` | Disconnects the producer; safe to call even if never connected |

---

## 🏭 KafkaConsumerService

Manages a single KafkaJS consumer with manual offset commit for at-least-once delivery.

| Method | Signature | Description |
|---|---|---|
| `connect` | `(brokers: string[], groupId: string, clientId: string, ssl?: boolean) => Promise<void>` | Creates and connects the KafkaJS consumer |
| `subscribe` | `(topic: string) => Promise<void>` | Subscribes to the topic from the latest offset |
| `run` | `(handler: (payload: EachMessagePayload) => Promise<void>) => Promise<void>` | Starts the consumption loop with `autoCommit: false` |
| `commit` | `(topic: string, partition: number, offset: string) => Promise<void>` | Commits a specific offset after a successful write or DLQ routing |
| `disconnect` | `() => Promise<void>` | Disconnects the consumer; safe to call even if never connected |

---

## 🏭 MongoWriterService

Manages a `MongoClient` for document writes. Use `lifetime: 'transient'` in IoC.

| Method | Signature | Description |
|---|---|---|
| `connect` | `(uri: string) => Promise<void>` | Opens the `MongoClient` connection |
| `getDb` | `(dbName: string) => Db` | Returns a `Db` handle; throws if not connected |
| `write` | `(dbName: string, collectionName: string, document: Record<string, unknown>, writeMode?: 'insert' \| 'upsert') => Promise<void>` | `insertOne` or `updateOne` with upsert on `_id` |
| `writeDLQ` | `(dbName: string, dlqCollection: string, payload: unknown) => Promise<void>` | Inserts a dead-letter record into a MongoDB collection |
| `disconnect` | `() => Promise<void>` | Closes the `MongoClient`; safe to call even if never connected |

---

## 🏭 DelegateLoaderService

Utility for loading delegate modules from the filesystem. Use this when embedding
`@kozen/etl-mk` as an SDK library and you need to load delegates outside of the standard
IoC pipeline flow. For pipeline services, prefer IoC-based resolution via `tools.assistant`.

### `loadFromFile(filePath: string, delegateType?: string): Promise<object>`

Loads a delegate module from disk. Auto-detects ESM (`.mjs`) vs CJS from the file extension
unless `delegateType` is provided explicitly. Normalises paths with `pathToFileURL` for
Windows compatibility.

Throws with a descriptive message when the file cannot be found or cannot be imported.

```typescript
const loader   = new DelegateLoaderService();
const delegate = await loader.loadFromFile('/app/delegates/orders.mjs');
```

### `dispatch(delegate: object, event: unknown, tools: unknown, operationType?: string): Promise<unknown>`

Selects and invokes the correct handler from a loaded delegate object. Handler selection:

1. `delegate[operationType]` — specific named handler (e.g., `insert`, `update`)
2. `delegate.message` — generic message handler
3. `delegate.on` — alias for generic handler
4. `delegate.default` — catch-all handler
5. Returns `event` unchanged when no handler is found.

```typescript
const result = await loader.dispatch(delegate, changeEvent, tools, 'insert');
```

---

## 📚 References

- [Delegate Pattern](https://github.com/kozen-labs/etl-mk/wiki/Delegate) — handler signatures and DLQ details
- [Kozen Integration](https://github.com/kozen-labs/etl-mk/wiki/Kozen-Integration) — IoC token reference
- [Kozen Engine — Public API](https://github.com/kozen-labs/engine/wiki) — `BaseService`, `IIoC`, `IDependency`
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY) — usage terms and licence

---

← Previous: [Delegate](https://github.com/kozen-labs/etl-mk/wiki/Delegate) | Next: [Kozen Integration](https://github.com/kozen-labs/etl-mk/wiki/Kozen-Integration) →
