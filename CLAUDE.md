# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a reusable, open-source reporting platform ("reporting-stack") maintained by SolDevelo. It connects to any adopter's PostgreSQL database via CDC and delivers analytics through: Debezium → Kafka → ClickHouse → dbt → Airflow → Superset. The platform is project-agnostic; OpenLMIS/OLMIS is the first reference adopter.

The key architectural separation: this repo is the **platform** (infrastructure + runtime + generic tooling). Adopters provide domain-specific logic via **analytics packages** (core + optional extensions). Architecture principles and design rationale are in `docs/architecture.md`.

## Common Commands

```bash
# Start/stop
make up          # start all services
make down        # stop all services
make reset       # stop + wipe all volumes

# Setup (run after make up)
make setup       # full pipeline: connector + ClickHouse + dbt + Superset + verify
make recover     # restore broken pipeline: restart failed tasks, fix consumers
make recover-slot # recover from invalidated replication slot (drops slot, re-snapshots) — see docs/runbook-slot-recovery.md

# Observe
make ps          # running services
make logs        # tail all logs (SVC=kafka to filter)
make build       # rebuild Docker images

# Connector management
make register-connector    # create/update CDC connector (publication preflight runs first)
make connector-status      # show connector + task status
make delete-connector      # remove connector
make connector-refresh     # auto-detect new tables → incremental snapshot (MODE=reset for full re-snapshot fallback)
make snapshot-tables TABLES=schema.t1,schema.t2  # incremental snapshot via Debezium signal channel — see docs/runbook-add-tables.md

# Bootstrap (direct PG → ClickHouse — see docs/runbook-initial-load.md / docs/runbook-backfill.md)
make bootstrap-export  # COPY rows from source PG to .bootstrap/export-<ts>/
make bootstrap-import  # load latest export into raw.events_<topic>

# Verification (sequential)
make verify-services    # Kafka, Connect, Kafka UI, ClickHouse health
make verify-cdc         # Debezium connector + CDC topics exist
make verify-ingestion   # ClickHouse raw landing has data
make verify-dbt        # dbt build succeeds, curated marts have data
make verify-airflow    # Airflow healthy, platform_refresh DAG registered
make verify-superset   # Superset healthy, dashboard exists
make verify-packages   # full package pipeline: validate + build + import + dashboards
make reconcile         # cross-system: PG source row counts + PK checksums vs curated marts

# ClickHouse
make clickhouse-init   # create/update raw landing tables (idempotent)

# dbt
make dbt-build         # run dbt deps + build (Docker-based)
make dbt-test          # run dbt tests only

# Superset
make superset-import   # import dashboards from analytics packages

# Packages
make package-fetch     # fetch packages from Git (requires ANALYTICS_CORE_GIT_URL)
make package-validate  # validate extension packages (extend-only rules)
```

## Architecture

```
Adopter PostgreSQL (external)
  └─▶ Debezium CDC (Kafka Connect plugin)
        └─▶ Kafka (KRaft, no ZooKeeper)
              └─▶ ClickHouse
                    ├─▶ raw landing (append-only, for debug/replay/backfill)
                    └─▶ curated marts (BI contract — dashboards query only these)
                          ├─▶ dbt Core transformations
                          │     └─▶ Airflow orchestration
                          └─▶ Superset / Power BI (planned)
```

Services in `compose/docker-compose.yml`: `kafka`, `kafka-connect`, `kafka-ui`, `clickhouse`, `airflow-db`, `airflow-init`, `airflow-scheduler`, `airflow-webserver`, `superset-db`, `superset-init`, `superset`. All have healthchecks. `kafka-connect` depends on `kafka` being healthy before starting.

## Platform + Packages Model

- **Platform** (this repo): infrastructure, compose, scripts, dbt runner, generic macros
- **Core package** (adopter-owned, required): Debezium connector config, dbt models/tests, Superset assets
- **Extension packages** (optional, additive-only): new dbt marts + Superset dashboards; must not modify core or change ingestion

Example packages live in `examples/` as permanent reference documentation:
- `examples/olmis-analytics-core/` — reference core package for OpenLMIS
- `examples/olmis-analytics-malawi/` — reference extension package

Packages are loaded via `ANALYTICS_CORE_PATH` and `ANALYTICS_EXTENSIONS_PATHS` env vars.

## Configuration

All configuration is environment-driven (`.env` file, templated from `.env.example`). The Debezium connector config uses `envsubst` for variable substitution at registration time.

Key env var groups: `SOURCE_PG_*` (source database), `DEBEZIUM_*` (CDC settings), `KAFKA_*`, `ANALYTICS_CORE_PATH`, `ANALYTICS_EXTENSIONS_PATHS`, service ports.

## Code Conventions

- **Shell scripts**: bash strict mode (`set -euo pipefail`), source `.env` from repo root, use `python3 -c` for JSON processing
- **Indentation**: 2 spaces default; 4 spaces for Python; tabs for Makefile (per `.editorconfig`)
- **Secrets in output**: scripts run in CI consoles and container logs, so never print a Kafka Connect `/config` response, a rendered connector config or any `*password*` value unmasked; new code keeps secrets out of command-line arguments too (stdin or a pass-through `-e VAR`; older scripts still pass them as arguments)
- **SQL**: lowercase keywords, 2-space indent
- **Python**: PEP 8
- Contributions follow `CONTRIBUTING.md`: conventional commits, feature branches, AGPL-3.0

## Testing Environment (openlmis-ref-distro)

The sibling repository at `../openlmis-ref-distro` (branch `reporting-stack-integration`) is the production-like testing environment for this platform. It runs the full OpenLMIS system with a PostgreSQL database configured for CDC.

**This is a live integration target, not a read-only reference.** When implementing tasks from the implementation plan, you should update the ref-distro integration as needed — for example, adding new services to the compose overlay, updating the init SQL with new tables, or adjusting network configuration.

Key files in ref-distro:
- `docker-compose.reporting-stack.yml` — compose overlay that creates the `reporting-shared` network and runs the DB init container
- `reporting-stack/init-db.sql` — idempotent CDC SQL (publication, heartbeat, replication role)
- `reporting-stack/wait-and-init.sh` — init container entrypoint (waits for Flyway, runs SQL)

How to run both stacks together:

```bash
# 1. Start ref-distro with reporting overlay
cd ../openlmis-ref-distro
docker compose -f docker-compose.yml -f docker-compose.reporting-stack.yml up -d --build --force-recreate

# 2. Start reporting stack (this repo)
cd ../openlmis-reporting
cp .env.example .env  # set SOURCE_PG_HOST=olmis-db, SOURCE_PG_USER=postgres, SOURCE_PG_PASSWORD=p@ssw0rd
make up
make setup

# 3. Verify (already run by make setup, but can re-run)
make verify-services && make verify-cdc && make verify-ingestion
```

Networking: the `reporting-shared` Docker network is created by the ref-distro overlay. The reporting stack's `kafka-connect` joins it as external. The DB is accessible as `olmis-db` on this network.

**Important:** `kafka-connect` needs `KAFKA_HEAP_OPTS: "-Xms256m -Xmx512m"` to avoid OOM when running alongside the full OLMIS stack (which consumes ~28GB RAM).

## Documentation

- `docs/architecture.md` — architecture principles, design rationale, package contract
- `docs/development.md` — developer workflow, step-by-step verification, debugging
- `docs/source-db-setup.md` — source database configuration, WAL safety, network setup
- `docs/usage-guide.md` — practical how-tos: add tables, dbt models, Superset charts, author packages
- `docs/operations.md` — operational runbook (normal ops, failure recovery, monitoring)
- `docs/runbook-add-tables.md`, `docs/runbook-slot-recovery.md`, `docs/runbook-initial-load.md`, `docs/runbook-backfill.md`, `docs/runbook-source-upgrade.md` — task-specific runbooks

## Implementation Status

The platform is MVP-complete: base infrastructure (Kafka + Connect + ClickHouse + dbt + Airflow + Superset), package system with the OLMIS core + Malawi extension, pipeline stability hardening, latest-stable version pins, the full dashboard migration from mw-distro, and the bootstrap/backfill/slot-recovery + reconciliation workstream. Monitoring and alerting (Prometheus/Grafana wiring, SLA-driven alert routes) is the remaining post-MVP item — see `docs/operations.md` for the manual checks operators run today.
