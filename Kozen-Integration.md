# 🏭 Kozen Integration

`@kozen/etl-mk` is a standard Kozen module. It follows the same structural contract as
every other module in the `@kozen/*` ecosystem and integrates with the Kozen engine's CLI,
IoC container, and module-loading system.

---

## 🔧 Module alias

The module registers itself with alias `etl-mk`. This alias is used by the Kozen engine to
route `--action=etl-mk:*` commands to `EtlCLIController` and to namespace IoC tokens.

---

## 🚀 Loading the module

```bash
npx kozen --moduleLoad=@kozen/etl-mk --action=etl-mk:start
```

The engine discovers the module entry point (`dist/index.js`), instantiates `EtlModule`,
and calls `register()` with the runtime type (`cli`).

Multiple modules can be loaded simultaneously:

```bash
npx kozen --moduleLoad=@kozen/etl-mk,@kozen/secret --action=etl-mk:start
```

Via environment variable:

```bash
KOZEN_MODULE_LOAD=@kozen/etl-mk npx kozen --action=etl-mk:start
```

---

## ⚙️ IoC token reference

`EtlModule.register()` returns the following dependency map to the Kozen IoC container.
All services use `lifetime: 'transient'`: a fresh instance is created per pipeline run,
keeping connection state isolated between runs.

| Token | Class | Lifetime | Notes |
|---|---|---|---|
| `etl-mk:pipeline` | `EtlPipelineService` | transient | Root orchestrator |
| `etl-mk:mongo-to-kafka` | `MongoToKafkaService` | transient | MK direction |
| `etl-mk:kafka-to-mongo` | `KafkaToMongoService` | transient | KM direction |
| `etl-mk:kafka-producer` | `KafkaProducerService` | transient | Injected into MK and KM services |
| `etl-mk:kafka-consumer` | `KafkaConsumerService` | transient | Injected into KM service |
| `etl-mk:mongo-writer` | `MongoWriterService` | transient | Injected into KM service |
| `etl-mk:controller:cli` | `EtlCLIController` | transient | Registered only when `config.type === 'cli'` |

---

## 🧠 Delegate loading via IoC

The delegate file path is wrapped in a Kozen `IDependency` descriptor when the CLI fills
arguments:

```typescript
mk['delegate'] = {
  key:        'etl-mk:delegate:source',
  file:       '/app/delegates/orders.mjs',
  type:       'instance',
  moduleType: 'esm'
};
```

At runtime, `MongoToKafkaService` passes `options.mk.delegate` to `ChangeStreamService.start()`,
which resolves it through the IoC container. `KafkaToMongoService` calls
`this.assistant?.get<IKafkaDelegate>(km.delegate)` directly.

The IoC container loads the file, caches the instance under the given key, and injects it
into the pipeline. On subsequent runs with the same key, the cached instance is reused.

---

## 🏭 Composing with other Kozen modules

Because delegates receive `tools.assistant` (the IoC container), they can resolve any other
registered Kozen service inside a handler:

```javascript
// delegates/enriched-orders.mjs
export async function insert(change, tools) {
  const secretSvc = await tools.assistant.get('secret:service');
  const apiKey    = await secretSvc.get('EXTERNAL_API_KEY');
  // call external API with apiKey...
  return { id: change.fullDocument._id.toString(), enriched: true };
}
```

This makes `@kozen/etl-mk` composable with `@kozen/secret`, `@kozen/iam-rectification`,
and any other module loaded in the same engine instance.

---

## 🔧 Overriding service implementations

To replace a service (for example, substituting `KafkaProducerService` with a custom
implementation), register a dependency under the same IoC token in a custom module and
load both modules:

```bash
npx kozen --moduleLoad=@kozen/etl-mk,my-custom-module --action=etl-mk:start
```

The last registration for a given token wins in the Kozen IoC container.

---

## 🔧 Kozen Trigger dependency

`MongoToKafkaService` extends `ChangeStreamService` from `@kozen/trigger`. The trigger
package is declared as a runtime dependency in `package.json` and is available when
`@kozen/etl-mk` is loaded. The `ChangeStreamService` class is used via inheritance, not
through an IoC token; `@kozen/trigger`'s own IoC registrations are separate and are only
available if `@kozen/trigger` is also explicitly loaded via `--moduleLoad`.

---

## 🤖 Agentic mode — AI-assisted composition

When working in **VS Code with Claude Code** or a similar agentic editor, you can load
pre-built Kozen skills that give the assistant accurate knowledge of every IoC token, module
composition pattern, and delegate API — without reading source code or documentation manually.

Copy the relevant skills from `.agents/skills/` in the public repository into your project's
`.claude/skills/` directory, where Claude Code picks them up automatically:

```bash
git clone https://github.com/kozen-labs/agentic /tmp/kozen-agentic
cp -r /tmp/kozen-agentic/.agents/skills/kozen-etl-mk .claude/skills/
cp -r /tmp/kozen-agentic/.agents/skills/kozen-engine .claude/skills/
```

Then activate the relevant skill in the Claude Code panel:

```
/kozen-etl-mk
/kozen-engine
```

The assistant can scaffold delegate files that correctly resolve IoC services, generate
multi-module `--moduleLoad` commands, and flag integration errors before the pipeline runs.

See [Agentic Mode](https://github.com/kozen-labs/etl-mk/wiki/Agentic) for the full guide.

---

## 📚 References

- [API Reference](https://github.com/kozen-labs/etl-mk/wiki/API): service classes and types
- [Kozen Engine Wiki](https://github.com/kozen-labs/engine/wiki): IoC container, module loading, `IDependency`
- [Kozen Secret](https://github.com/kozen-labs/secret/wiki): secret management for delegates
- [Agentic Mode](https://github.com/kozen-labs/etl-mk/wiki/Agentic): skills and agents for Claude Code and VS Code, including install instructions
- [Disclaimer and Usage Policy](https://github.com/kozen-labs/etl-mk/wiki/POLICY): usage terms and licence

---

← Previous: [API](https://github.com/kozen-labs/etl-mk/wiki/API) | Next: [Deployment](https://github.com/kozen-labs/etl-mk/wiki/Deployment) →
