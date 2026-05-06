# API Reference

`@kozen/etl-mk` exposes a programmatic SDK via its barrel export. Import any combination of services directly to compose your own pipeline logic.

```typescript
import {
  EtlPipelineService,
  MongoToKafkaService,
  KafkaToMongoService,
  KafkaProducerService,
  KafkaConsumerService,
  MongoWriterService,
  DelegateLoaderService,
  EtlCLIController
} from '@kozen/etl-mk';
```

---

## Types

```typescript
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
  groupId?:  string;
  clientId?: string;
  ssl?:      boolean;
}
```

### `IMongoToKafkaConfig`

```typescript
interface IMongoToKafkaConfig {
  source:      IMongoConfig;
  destination: IKafkaConfig;
  delegate?:   IDependency;   // presence enables the pipeline
  dlqTopic?:   string;
}
```

### `IKafkaToMongoConfig`

```typescript
interface IKafkaToMongoConfig {
  source:         IKafkaConfig;
  destination:    IMongoConfig;
  delegate?:      IDependency;  // presence enables the pipeline
  writeMode?:     'insert' | 'upsert';
  dlqTopic?:      string;
  retryAttempts?: number;
  retryDelayMs?:  number;
}
```

### `IEtlOptions`

```typescript
interface IEtlOptions {
  flow?: string;
  mk?:   IMongoToKafkaConfig;
  km?:   IKafkaToMongoConfig;
}
```

---

## EtlPipelineService

Orchestrates MK and KM pipelines concurrently. A missing `delegate` silently skips that direction.

```typescript
const pipeline = new EtlPipelineService(/* injected dependencies */);
const result = await pipeline.start(options);
// result.await === true  → at least one pipeline is running
// result.await === false → no active delegate; process exits
```

**Method:** `start(options: IEtlOptions): Promise<{ await: boolean }>`

---

## MongoToKafkaService

MongoDB change stream consumer that transforms events and publishes them to Kafka. Extends `ChangeStreamService` from `@kozen/trigger`.

**Method:** `start(options: IEtlOptions): Promise<void>`

Connects the Kafka producer then opens the MongoDB change stream cursor.

---

## KafkaToMongoService

Kafka consumer that writes transformed messages to MongoDB with retry and DLQ routing.

**Method:** `start(options: IEtlOptions): Promise<void>`

Resolves the delegate via IoC, connects consumer and writer, then enters the message loop.

---

## KafkaProducerService

Manages a single KafkaJS producer connection. Use `lifetime: 'transient'` in IoC — one instance per pipeline run.

| Method | Description |
|---|---|
| `connect(brokers, clientId, ssl?)` | Creates and connects the KafkaJS producer |
| `publish(topic, payload, key?, headers?)` | Publishes a single JSON-serialised message |
| `publishDLQ(dlqTopic, payload, error)` | Routes a failed payload to the dead-letter topic |

---

## KafkaConsumerService

Manages a single KafkaJS consumer with manual offset commit for at-least-once delivery.

| Method | Description |
|---|---|
| `connect(brokers, groupId, clientId, ssl?)` | Creates and connects the KafkaJS consumer |
| `run(topic, handler)` | Starts the consumption loop with `autoCommit: false` |
| `commit(topic, partition, offset)` | Commits a specific offset after a successful write or DLQ routing |

---

## MongoWriterService

Manages a MongoClient for document writes. Use `lifetime: 'transient'` in IoC.

| Method | Description |
|---|---|
| `connect(uri)` | Opens the MongoClient connection |
| `write(database, collection, doc, writeMode)` | Upserts on `_id` when `writeMode` is `'upsert'`; falls back to `insertOne` |

---

## DelegateLoaderService

Utility for loading delegate modules from the filesystem. Use this when embedding `@kozen/etl-mk` as an SDK library and you need to load delegates outside of the standard IoC pipeline flow. For pipeline services, prefer IoC-based resolution.

### `loadFromFile(filePath, delegateType?)`

Loads a delegate module from disk. Auto-detects ESM (`.mjs`) vs CJS from the file extension unless `delegateType` is provided explicitly.

```typescript
const loader = new DelegateLoaderService();
const delegate = await loader.loadFromFile('/app/delegates/orders.mjs');
```

Throws with a descriptive message when the file cannot be found or cannot be imported.

### `dispatch(delegate, event, tools, operationType?)`

Selects and invokes the correct handler from a loaded delegate object. Handler selection precedence:

1. `delegate[operationType]` — specific named handler (e.g., `insert`, `update`)
2. `delegate.message` — generic message handler
3. `delegate.on` — alias for generic handler
4. `delegate.default` — catch-all handler
5. If no handler is found, returns `event` unchanged.

```typescript
const result = await loader.dispatch(delegate, changeEvent, tools, 'insert');
```
