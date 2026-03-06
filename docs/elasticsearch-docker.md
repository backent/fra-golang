# Elasticsearch Docker Guide

This guide explains how to run Elasticsearch using Docker for both local development and production environments.

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) >= 20.10
- [Docker Compose](https://docs.docker.com/compose/install/) >= 2.x

---

## Configuration Reference

All settings are controlled via the `.env.docker` file.

| Variable           | Default  | Description                                                            |
|--------------------|----------|------------------------------------------------------------------------|
| `ES_MEM_LIMIT`     | `1g`     | Docker container memory limit (e.g. `512m`, `1g`, `2g`, `4g`)        |
| `ES_HEAP_SIZE`     | `512m`   | JVM heap size. Keep at ~50% of `ES_MEM_LIMIT`                        |
| `ES_REPLICAS`      | `0`      | Number of index replicas. Requires multiple nodes if > 0              |
| `ELASTIC_PASSWORD` | —        | (Production only) Password for the `elastic` user                     |
| `CLUSTER_NAME`     | `fra-cluster` | (Production only) Elasticsearch cluster name                    |

---

## Local Development

Local mode runs a **single-node** Elasticsearch with **no TLS and no authentication** for ease of use.

The fra-golang app automatically uses HTTP (`http://localhost:9200`) when `ELASTIC_CRT_FILE` is not set in `.env`.

### Quick Start

**1. Configure**

```bash
# Copy the example config and adjust values as needed
cp docker.env.example .env.docker
```

**2. Start Elasticsearch**

```bash
docker-compose --env-file .env.docker up -d
```

**3. Verify it's running**

```bash
curl http://localhost:9200
# Expected: {"name":"...","cluster_name":"...","tagline":"You Know, for Search"}
```

**4. Configure the app**

In your app's `.env`, make sure `ELASTIC_CRT_FILE` is empty:

```env
ELASTIC_CRT_FILE=
ELASTIC_USERNAME=
ELASTIC_PASSWORD=
```

**5. Re-index documents**

```bash
go run commands/script/elastic_reindex_all.go
```

### Changing Memory

Edit `.env.docker` (your local copy of `docker.env.example`):

```env
ES_MEM_LIMIT=2g     # Container memory limit
ES_HEAP_SIZE=1g     # JVM heap (keep at ~50% of ES_MEM_LIMIT)
```

Then restart:

```bash
docker-compose --env-file .env.docker down
docker-compose --env-file .env.docker up -d
```

### Changing Replicas

> **Note:** Replicas > 0 requires running multiple Elasticsearch nodes. On a single node, unassigned replicas are normal and harmless for local dev.

Edit `.env.docker`:

```env
ES_REPLICAS=1
```

To run multiple nodes (e.g. 3 nodes with 2 replicas):

```bash
docker-compose --env-file .env.docker up -d --scale elasticsearch=3
```

Then re-apply the index template:

```bash
docker-compose --env-file .env.docker restart elasticsearch-setup
```

### Stop / Clean Up

```bash
# Stop containers (keeps data)
docker-compose --env-file .env.docker down

# Stop and delete all data
docker-compose --env-file .env.docker down -v
```

---

## Production

Production mode enables **TLS, authentication, and multi-node clustering**.

### Step 1: Generate TLS Certificates

Run this once to generate certificates:

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml \
  --env-file .env.docker \
  --profile setup \
  run --rm elasticsearch-certs
```

Certificates are saved to `./docker/elasticsearch/certs/`.

### Step 2: Configure

Edit your `.env.docker` (copied from `docker.env.example`) with production values:

```env
ES_MEM_LIMIT=4g
ES_HEAP_SIZE=2g
ES_REPLICAS=1

ELASTIC_PASSWORD=your_strong_password_here
CLUSTER_NAME=fra-cluster
```

### Step 3: Start the Cluster

Single node with security:

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml \
  --env-file .env.docker up -d
```

Multi-node cluster (e.g. 3 nodes):

```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml \
  --env-file .env.docker up -d --scale elasticsearch=3
```

### Step 4: Configure the App

Copy the generated CA cert to your app directory:

```bash
cp ./docker/elasticsearch/shared/http_ca.crt ./http_ca.crt
```

Set in your app's `.env`:

```env
ELASTIC_CRT_FILE=http_ca.crt
ELASTIC_USERNAME=elastic
ELASTIC_PASSWORD=your_strong_password_here
```

Also update `libs/elastic.go` to use the production host instead of `localhost`:

```go
address := []string{"https://<your-es-host>:9200"}
```

### Step 5: Re-index Documents

```bash
go run commands/script/elastic_reindex_all.go
```

---

## Common Commands

| Task                         | Command                                                                 |
|------------------------------|-------------------------------------------------------------------------|
| Start (local)                | `docker-compose --env-file .env.docker up -d`                                                   |
| Start (production)           | `docker-compose -f docker-compose.yml -f docker-compose.prod.yml --env-file .env.docker up -d`  |
| View logs                    | `docker-compose logs -f elasticsearch`                                                           |
| Check cluster health         | `curl http://localhost:9200/_cluster/health?pretty`                                              |
| Check index                  | `curl http://localhost:9200/fra_document_search_global?pretty`                                   |
| Re-run setup (apply replicas)| `docker-compose --env-file .env.docker restart elasticsearch-setup`                              |
| Stop (keep data)             | `docker-compose --env-file .env.docker down`                                                     |
| Stop (delete data)           | `docker-compose --env-file .env.docker down -v`                                                  |
| Re-index from MySQL          | `go run commands/script/elastic_reindex_all.go`                                                  |

---

## Troubleshooting

**ES fails to start — "max virtual memory areas vm.max_map_count too low"**

```bash
# Run on host machine (Linux)
sudo sysctl -w vm.max_map_count=262144

# To persist across reboots, add to /etc/sysctl.conf:
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

**Container runs out of memory**

Increase `ES_MEM_LIMIT` and `ES_HEAP_SIZE` in `.env.docker`. Keep heap at ~50% of the mem limit.

**Replicas unassigned (yellow cluster status)**

This is expected on a single node. Either:
- Accept it (fine for local dev)
- Scale to more nodes: `docker-compose up -d --scale elasticsearch=<replica_count+1>`
