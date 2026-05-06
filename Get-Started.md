# Get Started

`@kozen/etl-mk` requires Node.js 18 or later and the Kozen engine CLI.

## Install

```bash
npm install @kozen/etl-mk
```

`kafkajs` and the MongoDB Node.js driver are bundled as runtime dependencies — no separate installation needed.

## Minimal: MongoDB → Kafka

Create a delegate file that handles the change events you care about:

```javascript
// delegates/orders.mjs
export async function insert(change, tools) {
  return {
    id:     change.fullDocument._id.toString(),
    status: change.fullDocument.status
  };
}
```

Set the required environment variables and run:

```bash
KOZEN_ETL_MK_SOURCE_URI=mongodb+srv://user:pass@cluster.mongodb.net/ \
KOZEN_ETL_MK_SOURCE_DATABASE=mydb \
KOZEN_ETL_MK_SOURCE_COLLECTION=orders \
KOZEN_ETL_MK_DESTINATION_BROKERS=broker1:9092 \
KOZEN_ETL_MK_DESTINATION_TOPIC=orders.events \
KOZEN_ETL_MK_DELEGATE_FILE=/app/delegates/orders.mjs \
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:start
```

Every `insert` event on `orders` is transformed by the delegate and published to `orders.events`.

## Minimal: Kafka → MongoDB

```javascript
// delegates/archive.mjs
export async function message(msg, tools) {
  return { ...msg, archivedAt: new Date() };
}
```

```bash
KOZEN_ETL_KM_SOURCE_BROKERS=broker1:9092 \
KOZEN_ETL_KM_SOURCE_TOPIC=orders.events \
KOZEN_ETL_KM_DESTINATION_URI=mongodb+srv://user:pass@cluster.mongodb.net/ \
KOZEN_ETL_KM_DESTINATION_DATABASE=mydb \
KOZEN_ETL_KM_DESTINATION_COLLECTION=orders_archive \
KOZEN_ETL_KM_DELEGATE_FILE=/app/delegates/archive.mjs \
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:start
```

## Bidirectional pipeline

Configure both `KOZEN_ETL_MK_*` and `KOZEN_ETL_KM_*` in the same `.env` file. Copy a ready-made template:

```bash
cp node_modules/@kozen/etl-mk/cfg/env.bidirectional.example .env
# edit .env with real connection strings and paths
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:start --envFile=.env
```

Both pipelines run concurrently in the same process. Each direction is independent and may use different MongoDB instances or Kafka clusters.

## Validate before starting

```bash
npx kozen --moduleLoad=@kozen/etl-mk --action=etl:validate --envFile=.env
```

Prints which required variables are missing without connecting to any service.

## What's next

- [Configuration](https://github.com/kozen-labs/etl-mk/wiki/Configuration) — full variable reference
- [Delegate pattern](https://github.com/kozen-labs/etl-mk/wiki/Delegate) — writing transform handlers
- [ETL via CLI](https://github.com/kozen-labs/etl-mk/wiki/ETL-via-CLI) — CLI flags and actions
