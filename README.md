# Commerce Event Analytics Pipeline

This project follows a storefront interaction from the browser to a ClickHouse query. The Next.js app records activity for its own admin dashboard and writes structured logs for a separate NiFi analytics pipeline.

## Features

- Browse, search, filter, and sort the product catalog. Open a product, change the cart, and complete a demo checkout.
- Record session events, page views, product views and time spent, cart actions, checkout activity, scroll depth, and click position.
- Inspect session counts, activity, orders, and revenue in the MongoDB-backed admin dashboard.
- Tail the JSON log with NiFi, archive raw events in MinIO, and shape the records for ClickHouse queries. The project includes a manual setup guide for the two NiFi flows.
- Query curated data in ClickHouse or connect a BI client such as Power BI. The Next.js admin dashboard runs independently of the ClickHouse pipeline.

## Tech stack

| Role | Tools |
| --- | --- |
| Storefront and admin | Next.js App Router, React, TypeScript, Tailwind CSS |
| Server and logging | Custom Node.js server and Pino JSON logs |
| Operational data | MongoDB and Mongoose |
| Ingestion and transformation | Apache NiFi |
| Raw storage | MinIO |
| Analytical queries | ClickHouse |
| Local runtime | Docker Compose |

## Architecture

```mermaid
flowchart TD
    browser["Storefront interactions"] --> app["Next.js tracking and checkout APIs"]
    app --> mongo[("MongoDB events and orders")]
    mongo --> admin["App admin dashboard"]
    app --> log["Shared JSON log"]
    server["Node.js request logs"] --> log
    log --> raw["NiFi · ingest"]
    raw --> minio[("MinIO · raw events")]
    minio --> curate["NiFi · transform"]
    curate --> ch[("ClickHouse · curated records")]
    ch --> bi["SQL or optional BI client"]
```

MongoDB serves the storefront and its admin page. The log pipeline uses a separate storage and query path.

## Setup and execution

Use Docker Engine with Compose v2 and Bash on Linux or WSL. Run this demo on a trusted local machine with sample activity and fictitious checkout details.

### 1. Clone and configure

```bash
git clone https://github.com/AdamAitOufkir/data-analytics-pipeline.git
cd data-analytics-pipeline
mkdir -p logs
cp -n .env.example .env
pwd
```

Edit `.env`. Set `APP_LOGS_DIR` to the absolute path of the new `logs/` directory. Fill in the four password variables with different URL-safe values of at least 16 characters. The MongoDB password is interpolated into a connection URI.

| Setting | Used by |
| --- | --- |
| `APP_LOGS_DIR` | Host directory shared by the app and NiFi |
| `SINGLE_USER_CREDENTIALS_PASSWORD` | NiFi console login |
| `MINIO_ROOT_PASSWORD` | MinIO and the NiFi object-store controller service |
| `CLICKHOUSE_PASSWORD` | ClickHouse and the NiFi load flow |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB and the storefront connection |

Docker initializes database credentials on a fresh volume. Changing `.env` alone does not rotate credentials in an existing database.

### 2. Start the services and generate activity

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

| Service | Address | What to open |
| --- | --- | --- |
| Storefront | http://localhost:3000 | Catalog, products, cart, and checkout |
| App admin | http://localhost:3000/admin | MongoDB-backed engagement and order metrics |
| NiFi | https://localhost:8443/nifi | Flow canvas |
| MinIO | http://localhost:9001 | Bucket and object browser |
| ClickHouse | http://localhost:8123 | HTTP endpoint for queries |
| MongoDB | `localhost:27017` | Operational product, order, and event data |

Browse the catalog, open a product, add it to the cart, and complete a demo checkout. Check the resulting server and activity records:

```bash
tail -n 10 logs/app.log
docker compose exec -T nifi tail -n 10 /opt/nifi/app-logs/app.log
```

The app writes the file at `/app/logs/app.log`. NiFi mounts it read-only at `/opt/nifi/app-logs/app.log`.

### 3. Configure the NiFi flows

Compose starts the component services. Create the two flows on the NiFi canvas. The [step-by-step runbook](BIGDATA_PIPELINE_RUNBOOK.md#12-step-by-step-nifi-ui-setup) shows each processor and setting.

1. In MinIO, create the `raw-app-logs` bucket. Use `http://minio:9000` for NiFi’s internal S3 endpoint.
2. In ClickHouse, create `analytics.app_logs_curated` and `analytics.app_logs_dashboard` using the SQL in the [runbook](BIGDATA_PIPELINE_RUNBOOK.md#123-create-the-clickhouse-database-and-tables).
3. Configure the raw ingest flow. Use `TailFile` on `/opt/nifi/app-logs/app.log`, split the JSON lines as needed, then use `PutS3Object` to archive them.
4. Configure the curated load flow. List and fetch the MinIO objects, transform the records, and insert them into ClickHouse. From NiFi, use the internal ClickHouse endpoint at `http://clickhouse:8123`.
5. Start the raw flow, then the curated flow. Generate another event, check that a raw object arrives in MinIO, and query the curated table.

```bash
docker compose exec -T clickhouse sh -c 'exec clickhouse-client --user "$CLICKHOUSE_USER" --password "$CLICKHOUSE_PASSWORD" --query "SELECT count() FROM analytics.app_logs_curated"'
```

A BI client can query the `analytics.app_logs_dashboard` view once the load flow is running. The [runbook’s verification steps](BIGDATA_PIPELINE_RUNBOOK.md#129-verify-each-stage) cover the raw bucket, curated rows, and dashboard options.

### 4. Develop or stop the demo

The Compose setup is the complete pipeline. To work on just the web app outside Docker, use a compatible Node.js installation and a reachable development MongoDB instance. Supply `MONGODB_URI`, optionally set `MONGODB_DB` and `APP_LOG_FILE`, then start the custom dev server:

```bash
npm ci
npm run dev
```

Run `docker compose stop` to stop the container stack and keep its stored data.

## Events and code paths

`POST /api/track` accepts a single event or a batch of up to 100. Events identify the action, browser user, and session. The server assigns the timestamp. Metadata varies with the action.

```json
{
  "event_type": "add_to_cart",
  "user_id": "demo-user-id",
  "session_id": "demo-session-id",
  "metadata": {
    "product_id": "demo-product-id",
    "product_name": "Demo keyboard",
    "price": 129
  }
}
```

| File | Purpose |
| --- | --- |
| [lib/tracking/client.ts](lib/tracking/client.ts) | Browser event queue and delivery |
| [Tracking API](app/api/track/route.ts) | Validates batches and records activity |
| [Checkout API](app/api/checkout/route.ts) | Creates demo orders and logs checkout steps |
| [server.js](server.js) and [lib/logger.cjs](lib/logger.cjs) | Node.js server and JSON logging |
| [lib/tracking/dashboard.ts](lib/tracking/dashboard.ts) | Aggregations for the app admin page |
| [BIGDATA_PIPELINE_RUNBOOK.md](BIGDATA_PIPELINE_RUNBOOK.md) | Processor settings, schema, verification, and troubleshooting |
