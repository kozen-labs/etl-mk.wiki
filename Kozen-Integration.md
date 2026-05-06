# Kozen Integration

`@kozen/etl-mk` is a standard Kozen module. It follows the same structural contract as every other module in the `@kozen/*` ecosystem and integrates with the Kozen engine's CLI, IoC container, and module-loading system.

---

## Module alias

The module registers itself with alias `etl`. This alias is used by the Kozen engine to route `--action=etl:*` commands to `EtlCLIController` and to namespace IoC tokens.

---

## Loading the module

```bash
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:start
```

The engine discovers the module entry point (`dist/index.js`), instantiates `EtlModule`, and calls `register()` with the runtime type (`cli`).

Multiple modules can be loaded simultaneously:

```bash
npx kozen --moduleLoad=@kozen/etl-mk,@kozen/trigger --action=etl:start
```

---

## IoC container

`EtlModule.register()` returns the dependency map to the Kozen IoC container. The following tokens are registered:

| Token | Class | Lifetime | Notes |
|---|---|---|---|
| `etl-mk:pipeline` | `EtlPipelineService` | transient | Root orchestrator |
| `etl-mk:mongo-to-kafka` | `MongoToKafkaService` | transient | MK direction |
| `etl-mk:kafka-to-mongo` | `KafkaToMongoService` | transient | KM direction |
| `etl-mk:kafka-producer` | `KafkaProducerService` | transient | Injected into MK service |
| `etl-mk:kafka-consumer` | `KafkaConsumerService` | transient | Injected into KM service |
| `etl-mk:mongo-writer` | `MongoWriterService` | transient | Injected into KM service |
| `etl:controller:cli` | `EtlCLIController` | transient | Registered only when `type=cli` |

All services use `lifetime: 'transient'` — a fresh instance is created per pipeline run, which keeps connection state isolated between runs.

---

## Delegate loading via IoC

The delegate file path is wrapped in a Kozen `IDependency` descriptor when the CLI fills arguments:

```typescript
mk['delegate'] = {
  key:        'etl-mk:delegate:source',
  file:       '/app/delegates/orders.mjs',
  type:       'instance',
  moduleType: 'esm'
};
```

At runtime, `MongoToKafkaService` and `KafkaToMongoService` call `this.assistant?.get<T>(options.delegate)` to resolve the delegate through the IoC container, which loads the file and caches the instance under the given key.

---

## Composing with other Kozen modules

Because delegates receive `tools.assistant` (the IoC container), they can resolve any other registered Kozen service inside a handler:

```javascript
// delegates/enriched-orders.mjs
export async function insert(change, tools) {
  const secretSvc = await tools.assistant.get('secret:service');
  const apiKey    = await secretSvc.get('EXTERNAL_API_KEY');
  // call external API with apiKey...
  return { id: change.fullDocument._id.toString(), enriched: true };
}
```

This makes `@kozen/etl-mk` composable with `@kozen/secret`, `@kozen/iam-rectification`, and any other module loaded in the same engine instance.

---

## Extending the module

To override a service implementation (e.g., replace `KafkaProducerService` with a custom version), register a dependency under the same IoC token in a custom module and load both modules:

```bash
npx kozen --moduleLoad=@kozen/etl-mk,my-custom-module --action=etl:start
```

The last registration for a given token wins in the Kozen IoC container.

---

## @kozen/trigger dependency

`MongoToKafkaService` extends `ChangeStreamService` from `@kozen/trigger`. The trigger module is declared as a runtime dependency (`dependencies` in `package.json`) and its services are available in the IoC container when `@kozen/etl-mk` is loaded.
