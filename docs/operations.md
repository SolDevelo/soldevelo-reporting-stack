# Operations Guide

How to monitor, maintain, and recover the reporting stack in a running environment.

## Deployment lifecycle

The reporting stack splits "platform setup" (light, idempotent) from "data build" (heavy, one-time). Treat them as separate phases of any deployment.

| When | Command | What it does | Cost |
| --- | --- | --- | --- |
| Fresh deployment | `make up` | Start all containers. | Seconds–minutes (image pulls on first build). |
|  | `make setup` | Wait for Kafka Connect, register CDC connector, init ClickHouse raw landing, import Superset dashboards, run verification checks. **Does not run dbt.** | <1 min on a warm host. |
|  | `make initial-dbt-build` | One-time `dbt build --full-refresh` over the full CDC history. Builds every staging and mart. | Minutes–hours depending on raw size and instance class. May require temporary instance sizing for the one-time scan (see "Initial build sizing"). |
| Redeploy / restart (existing data, no schema change) | `make up && make setup` | Re-stand-up the platform. The CDC connector resumes from its replication slot; ClickHouse raw tables and curated marts are unchanged. | <1 min. Safe to re-run any time. |
| Routine refresh | Airflow `platform_refresh` DAG (hourly by default) | Freshness check → `dbt build` (incremental) → `dbt test`. | Seconds–minutes per run, proportional to the delta in raw events. |
| Full reconcile (after suspected source deletes, dimension drift, or aging past the 3-year window) | `make initial-dbt-build` | Re-runs `dbt build --full-refresh`. Rebuilds every mart from current raw + source state. | Same as initial build. |

**Important:** Jenkins-style redeploy scripts should call `make setup` only. `make initial-dbt-build` is an explicit operator decision; running it on a redeploy is wasteful in the best case and a memory hazard in the worst (the `--full-refresh` scans every CDC event for the big incremental marts).

### Superset image changes

Anything that lives inside the Superset image rather than in the asset YAML needs
the image rebuilt and the container recreated. That covers `superset_config.py`
(registered colour schemes, feature flags) and the bundle patches under
`superset/patches`. An asset import alone will not pick them up.

    docker compose --env-file .env -f compose/docker-compose.yml build superset
    docker compose --env-file .env -f compose/docker-compose.yml up -d --force-recreate superset

The failure mode is quiet, which is why this has its own section: a dashboard that
names a colour scheme the running image does not register does not error. The
front end falls back to `supersetColors` and writes that back over the
dashboard's metadata on first render, so the dashboard looks merely wrong rather
than broken, and re-importing the assets does not fix it.

### Initial build sizing

`make initial-dbt-build` is the heaviest dbt operation. On the Malawi dev instance (`r5.xlarge`, 4 vCPU / 32 GiB) the `mart_stock_status` full-refresh dominates: it scans every event in `stg_requisition_line_items` (~28.8 M events when last measured) and joins to every dimension. Two settings keep the build safe:

- `threads: 1` is pinned in `dbt/profiles.yml` so concurrent model builds don't stack peak memory (and to dodge a `SESSION_IS_LOCKED` race in dbt-clickhouse 1.10). Incremental models are individually small, so the wall-clock penalty is negligible.
- The dbt profile passes `max_memory_usage` (default 20 GiB) as a `custom_setting`, so each query has its own cap. A misbehaving query fails fast with `MEMORY_LIMIT_EXCEEDED` instead of pushing ClickHouse to self-terminate (which would take the whole server down). Override with the `CLICKHOUSE_MAX_MEMORY_USAGE` env var (bytes) on hosts with more or less RAM.
- `CLICKHOUSE_MAX_THREADS` caps read parallelism (default `0` — one thread per core). Each read thread buffers its own chunks of the JSON envelope columns, so on many-core hosts the read stage alone can trip the cap. All four memory knobs are commented in `.env.example`.

If you still hit memory pressure, build in pieces — `dbt run --select stg_*` first, then individual marts — or temporarily upsize the instance. Once the initial build completes successfully, routine refreshes are cheap; the heavy step is amortized across all future hourly runs.

## Verifying the pipeline is healthy

Run these checks in order to confirm end-to-end data flow:

```bash
make verify-services    # Kafka, Connect, Kafka UI, ClickHouse healthy
make verify-cdc         # Connector running, topics exist, heartbeat advancing
make verify-ingestion   # ClickHouse raw tables have data
make verify-dbt         # Curated marts built and have data
make reconcile          # source PG vs curated marts (row counts + PK checksum)
```

If all pass, the pipeline is flowing normally. `make reconcile` is the strongest of the four — it catches cases where data exists in the right shape but doesn't match source row-for-row (e.g., a publication drift that silently dropped CDC events, a stale-snapshot bug, or a botched backfill).

## Common failure scenarios

### Source database restarted

**What happens:** Debezium loses the connection and retries for up to 5 minutes (`errors.retry.timeout: 300000`). If the database recovers within that window, CDC resumes automatically with no data loss.

**If the database is down longer than 5 minutes:** The connector task enters `FAILED` state. The watchdog service detects this within 30 seconds and restarts the task automatically. No manual action needed.

**How to verify:** `make connector-status` — all tasks should show `RUNNING`.

### Kafka Connect restarted

**What happens:** Connect restores connector configuration from its internal Kafka topics (`_connect-configs`, `_connect-offsets`, `_connect-status`). Connectors resume from their last committed offset — no data loss.

**If connector doesn't restore** (e.g., internal topics lost after `make reset`): The watchdog detects the missing connector and re-registers it. This triggers a full re-snapshot of the source database.

**How to verify:** `make connector-status`

### Reporting stack started before source database

**What happens:** Services start normally. The connector registration (during `make setup`) fails because the source DB is unreachable. The watchdog retries registration periodically until the DB becomes available.

**Manual alternative:** Once the source DB is up, run `make recover`.

### Pipeline silently stopped (data not updating)

**Most likely cause:** Connector task is in `FAILED` state. The connector itself shows `RUNNING` but the task inside it has failed — this is the most common silent failure mode.

**Fix:**

```bash
make connector-status     # check task states
make recover              # auto-fixes failed tasks
```

### Airflow scheduler OOM-killed or unhealthy

**Symptoms:** `airflow-scheduler` reports `unhealthy` during `make up`, the container restarts with exit 137, or a host alert (e.g. `HostOOMKill`) fires every few hours with an `oom-kill` line for the scheduler's cgroup in `journalctl -k`. Tasks orphaned by the kill are retried after the ~5-minute heartbeat timeout, so DAG runs usually still end green — the cost is a consumed retry and a delayed refresh.

**Cause:** the LocalExecutor forks `AIRFLOW__CORE__PARALLELISM` worker processes. Airflow's default is 32; tasks rotate across idle workers and each keeps ~15 MB after its first task, so the idle footprint creeps up to ~650 MB. The `airflow jobs check` healthcheck (every 30 s, ~115 MB) then pushes the container over its 768m `mem_limit`. Hosts with swap absorb this by swapping; hosts without swap OOM-kill the largest process.

**Fix:** the compose file defaults parallelism to `4`, which keeps the scheduler at ~310 MB idle and ~530 MB peak. If a deployment still runs 32 (an older compose file, or an override in `.env`), set `AIRFLOW__CORE__PARALLELISM=4` and recreate the scheduler with `make up`.

**When to raise it:** parallelism caps how many tasks run at once across all DAGs; anything beyond the cap waits in `queued` rather than failing. Both platform DAGs (`platform_refresh`, `backfill`) are linear with `max_active_runs=1`, so at most 2 tasks are ever running. Raise the value only if you add DAGs, parallel branches, dynamic task mapping, or higher `max_active_runs` — and add ~20 MB of `mem_limit` per extra worker. dbt and the backfill export run in their own containers via the Docker socket, so their memory does not count here; the backfill `import_to_clickhouse` step does.

### Replication slot invalidated

**What happens:** If the reporting stack was down for an extended period, PostgreSQL's `max_slot_wal_keep_size` (configured in source DB setup) invalidates the replication slot to protect disk space. CDC events during the gap are permanently lost from the stream; the source DB still has the correct current state.

**Recovery:**

```bash
make recover-slot
```

Interactive by default — confirms the slot is actually invalidated and prompts before destructive steps. Drops the orphan slot, re-registers the connector (which creates a fresh slot via `snapshot.mode=when_needed`), rebuilds dbt curated marts, and runs reconciliation as a final gate.

`FORCE=1 make recover-slot` skips prompts for automation. Exit code 0 = clean recovery; exit 2 = recovery procedure succeeded but reconciliation reported divergences (advisory — re-run `make reconcile` after CDC catches up).

Full procedure including troubleshooting and prevention: [runbook-slot-recovery.md](runbook-slot-recovery.md).

### Source database major upgrade

A PostgreSQL major upgrade (pg_upgrade, RDS in-place, Blue/Green) drops the replication slot and, with stale Connect offsets, leaves the re-registered connector FAILED. Follow [runbook-source-upgrade.md](runbook-source-upgrade.md): stop the watchdog, drain, stop + reset offsets + delete the connector, drop the slot, upgrade, check `wal_level` and the publication on the new cluster, re-register with `snapshot.mode=no_data` before writes resume (or `SKIP_DBT=1 make recover-slot` if they could not be blocked).

### Adding a new source table

```bash
# 1. ALTER PUBLICATION dbz_publication ADD TABLE schema.tablename on the source DB
# 2. Append the table to SOURCE_PG_TABLE_ALLOWLIST in .env
make connector-refresh   # default `auto` mode: diff + incremental snapshot of new tables only
```

The publication preflight inside `register-connector` (which `connector-refresh` calls) fails fast if any allowlist table is missing from the publication, with an actionable error. Full procedure (PK check, dbt model + Superset dataset updates, troubleshooting): [runbook-add-tables.md](runbook-add-tables.md).

### Bulk-loading or backfilling data

For initial-load of a new deployment with significant historical data, or for targeted refresh of specific tables after a model fix:

```bash
make bootstrap-export
make bootstrap-import
make dbt-build && make reconcile
```

For initial-load specifically (where Debezium hasn't run yet), set `DEBEZIUM_SNAPSHOT_MODE=no_data` for the subsequent `make register-connector` so the connector records the LSN baseline without re-snapshotting. Detailed procedures: [runbook-initial-load.md](runbook-initial-load.md) and [runbook-backfill.md](runbook-backfill.md).

## Cross-system reconciliation

`make reconcile` runs dbt tests tagged `reconcile` that compare each curated mart against its source PostgreSQL table on two invariants:

- **Row count**: `count()` from source vs target.
- **PK checksum**: `sum(cityHash64(primary_key))` from source vs target. Catches "right count, wrong rows" — a row swapped between two snapshots, a soft-deleted row that wasn't removed from the mart, etc.

The test reads source state on-demand via ClickHouse's `postgresql()` table function (ClickHouse joins the `reporting-shared` Docker network for this). When to run it:

- After any `make recover-slot` or `make bootstrap-import` — confirms the recovery left the data matching source.
- After a manual `ALTER PUBLICATION` or any operator-driven change to which tables are captured.
- Routinely (weekly or so) as a data-quality sanity check; a divergence indicates either a CDC gap, a model bug, or a publication misalignment.

**Reading a failure:** the test returns rows for each divergent metric (`metric`, `source_value`, `target_value`, `delta`). The compiled SQL is at `dbt/target/compiled/olmis_analytics_core/models/marts/schema.yml/reconcile_with_source_*.sql` — copy it into `clickhouse-client` for inspection.

**Extending coverage:** add a `data_tests:` block referencing `reconcile_with_source` to the relevant mart in `schema.yml`. See the docstring at `examples/olmis-analytics-core/dbt/tests/generic/reconcile_with_source.sql` for the argument schema and a `target_filter` example for marts that include synthetic rows.

## The watchdog service

The `connect-watchdog` container runs alongside Kafka Connect and polls connector health every 30 seconds. It handles:

| Condition | Action |
|---|---|
| Kafka Connect unreachable | Waits and retries |
| Connector missing (404) | Re-registers from the analytics-core package config |
| Connector task FAILED | Restarts the task via Connect REST API |
| Everything healthy | No action (silent) |

**Configuration:**

| Variable | Default | Description |
|---|---|---|
| `WATCHDOG_INTERVAL` | `30` | Seconds between health checks |

**Logs:** `docker compose --env-file .env -f compose/docker-compose.yml logs -f connect-watchdog`

## make recover

One-command pipeline restoration. Safe to run any time — it's idempotent.

```bash
make recover
```

Steps performed:
1. Verifies core services are healthy
2. Checks connector status
3. Restarts any `FAILED` tasks, or re-registers the connector if missing
4. Verifies CDC is streaming (heartbeat advancing)
5. Checks ClickHouse Kafka consumers for transport errors — restarts ClickHouse if needed
6. Verifies ClickHouse ingestion

Note: if the watchdog fires during a `make recover` run, both may restart the same task simultaneously. This is safe — the Kafka Connect API handles duplicate restarts gracefully.

Use this when:
- You suspect the pipeline stopped flowing
- After a source DB restart that exceeded the retry window
- After restarting the reporting stack
- As a general "make it work" command

## Monitoring recommendations

For production deployments, monitor these signals:

| Signal | What to watch | Threshold |
|---|---|---|
| Connector task state | `FAILED` tasks | Any FAILED task = alert |
| Replication slot lag | `pg_replication_slots.confirmed_flush_lsn` lag | > 50% of `max_slot_wal_keep_size` |
| Replication slot status | `pg_replication_slots.wal_status` | `lost` = immediate action |
| ClickHouse freshness | `max(_ingested_at)` in raw tables | Older than expected refresh interval |
| Airflow DAG status | `platform_refresh` DAG failures | Any failure = investigate |
| Kafka consumer lag | ClickHouse Kafka Engine consumer group | Growing lag = ClickHouse falling behind; lag older than `KAFKA_LOG_RETENTION_HOURS` = events lost |
| Kafka disk usage | `du -sh /var/lib/kafka/data` in the `kafka` container (`docker system df -v` shows the apparent size, inflated by sparse 10 MB index files per partition) | Bounded by topic retention; grows with re-snapshots |
| Connector without tasks | `/connectors/<name>/status` with state `UNASSIGNED` or an empty `tasks` list | The watchdog only acts on `FAILED` tasks or a missing connector — alert |

The Airflow `platform_refresh` DAG includes a freshness gate — if raw data is stale (older than `FRESHNESS_MAX_AGE_MINUTES`, default 60), it skips the dbt build to avoid serving stale curated data.

## Upgrade notes

### Kafka logs moved to the `kafka_data` volume

Earlier versions did not set `KAFKA_LOG_DIRS`, so the broker kept every topic in `/tmp/kafka-logs` inside the container: the `kafka_data` volume stayed empty, the data was lost whenever the container was recreated, and its growth showed up under "Containers" in `docker system df`, not under volumes. The broker now writes to the volume and deletes closed log segments older than `KAFKA_LOG_RETENTION_HOURS` (default 72). A segment closes at 1 GiB or after 7 days, so a re-snapshot is pruned within the retention window while a quiet topic can keep its data for up to 7 days plus the retention.

**What a plain `make up` does on an existing deployment:** it recreates `kafka` with an empty log while `kafka-connect` and `clickhouse` keep running. The worker loses its internal topics (`_connect-configs`, `_connect-offsets`, `_connect-status`), auto-creates them again without `cleanup.policy=compact`, and the connector stays `UNASSIGNED` with no tasks. The ClickHouse Kafka consumers stay without partition assignments until ClickHouse is restarted. The watchdog reacts to neither, so CDC stops silently. Events ClickHouse had not consumed before the swap are lost with the old broker.

**Rollout without a re-snapshot.** The replication slot keeps its position while Kafka is replaced, so the connector can resume from it with `snapshot.mode=no_data`. The condition is that ClickHouse has consumed everything first: events the slot has already confirmed but ClickHouse has not read are lost with the old broker. That is why the connector is stopped before the lag check, and the block does not continue until the lag is 0.

Update the checkout to the new version first, then run the block from the repository root (it reads `.env`):

```bash
set -a; . ./.env; set +a
dc() { docker compose --env-file .env -f compose/docker-compose.yml "$@"; }  # add -f <overlay> if you use COMPOSE_OVERLAY
CONNECTOR=openlmis-postgres-cdc  # "name" in $ANALYTICS_CORE_PATH/connect/*.json
CONNECT="localhost:${CONNECT_PORT:-8083}"

# 1. Stop the watchdog and the connector; from here on nothing new reaches Kafka (the slot keeps its position)
dc stop connect-watchdog
curl -sfS -X PUT "$CONNECT/connectors/$CONNECTOR/stop"
until curl -s "$CONNECT/connectors/$CONNECTOR/status" | grep -q '"state":"STOPPED"'; do echo "waiting for STOPPED"; sleep 2; done

# 2. Wait until ClickHouse has read everything, then stop Kafka Connect
lag() { dc exec -T kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --all-groups 2>/dev/null \
  | awk '$1 ~ /^clickhouse_raw_/ {n++; if ($6 ~ /^[0-9]+$/) s+=$6; else u++} END {print (!n ? "no-groups" : u ? "uncommitted" : s+0)}'; }
until [ "$(lag)" = 0 ]; do echo "ClickHouse lag: $(lag)"; sleep 5; done
dc stop kafka-connect

# 3. Recreate only the broker, then reconnect ClickHouse and start Kafka Connect on it
dc up -d --wait --no-deps kafka
dc restart clickhouse                     # its Kafka consumers do not recover from the broker swap on their own
dc up -d --wait --no-deps kafka-connect   # GET /connectors now returns []

# 4. Re-attach from the slot, wait until the first offset is committed, return to the default snapshot mode
DEBEZIUM_SNAPSHOT_MODE=no_data make register-connector
until curl -s "$CONNECT/connectors/$CONNECTOR/offsets" | grep -q lsn; do echo "waiting for the first offset"; sleep 5; done
make register-connector

# 5. Start the rest (watchdog included) and check
make up
make verify-cdc verify-ingestion
```

`DEBEZIUM_SNAPSHOT_MODE=no_data` on the command line only takes effect if `.env` does not set `DEBEZIUM_SNAPSHOT_MODE`. Wait for the offset in step 4 before going back to the default mode: `when_needed` without a stored offset runs a full snapshot. If step 2 keeps printing a non-zero, `uncommitted` or `no-groups` lag, ClickHouse is not consuming: fix that first (`make recover`) or take the fallback below. Afterwards `ls /var/lib/kafka/data` in the `kafka` container lists the CDC topics and `/tmp` holds no Kafka logs.

**Already ran `make up` and the connector is `UNASSIGNED`:** run `dc stop connect-watchdog kafka-connect`, delete the three topics `_connect-configs`, `_connect-offsets` and `_connect-status` (`dc exec -T kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic <name>`), then continue from step 3 with `dc restart clickhouse` and `dc up -d --wait --no-deps kafka-connect`. Changes written after the swap are kept by the slot unless it was invalidated (`wal_status = lost`); events ClickHouse had not consumed before the swap are gone. Run `make reconcile` afterwards and take the fallback if it reports a mismatch.

**Fallback:** if the lag in step 2 cannot reach 0, the slot is lost or `make reconcile` disagrees, run a full re-snapshot with `FORCE=1 make recover-slot` ([runbook-slot-recovery.md](runbook-slot-recovery.md)), wait until the snapshot has finished and then run `make initial-dbt-build`. A throwaway environment can simply be recreated with `make reset`.

## Planned version upgrades

### ClickHouse 26.8 LTS — target window: ~September 2026

ClickHouse 25.8 LTS (the version pinned in `compose/docker-compose.yml`) was released August 2025 and receives security/bug fixes for ~12 months. The next LTS line is expected to be **26.8** (ClickHouse cuts LTS releases at the `.3` and `.8` minor versions twice per year). Once 26.8 is published and has had ~1 month of patch releases, plan a coordinated upgrade.

Upgrade checklist (when 26.8 ships):
1. Verify the `clickhouse/clickhouse-server:26.8.x.y-alpine` tag is available on Docker Hub
2. Read the 26.x release notes for breaking changes affecting Kafka engine DDL, JSONExtract functions, and `kafka_handle_error_mode = 'stream'` (these are the surfaces our pipeline depends on)
3. Bump the image tag in `compose/docker-compose.yml` and the version note in its header
4. `make reset && make up && make setup` against a non-production source, then run all `make verify-*` targets
5. Update the version note at the top of `docs/operations.md` to point at the next LTS

Until then, periodically pick up new patch releases on the `25.8.x.y-alpine` line for security fixes (the `.x.y` segment moves; the `25.8` major.minor stays).

### Superset 6.1.0 stable — move off the `6.1.0rc3` pre-release pin

`superset/Dockerfile` is currently pinned to `apache/superset:6.1.0rc3-py312` (a release candidate). This is intentional: Superset 6.0.0 stable has a native-filter bug ([apache/superset#34617](https://github.com/apache/superset/issues/34617)) where the dashboard filter Apply button stays disabled and user selections never propagate to chart queries. The fix (PR [#38479](https://github.com/apache/superset/pull/38479)) was merged into Superset master after 6.0.1 was cut, so neither 6.0.0 nor 6.0.1 contain it; 6.1.0rc3 does.

When **Superset 6.1.0 stable** ships:
1. Confirm `apache/superset:6.1.0-py312` (or whatever the final tag is) is available on Docker Hub
2. Edit `superset/Dockerfile` — change the base image from `6.1.0rc3-py312` to the stable tag, and remove the comment block explaining the rc pin
3. Re-build (`make build SVC=superset-init`) and restart Superset
4. Smoke-test filter behavior on every dashboard (Apply button enables on filter pick → charts re-query with the filter applied) — `make verify-superset` does not cover this; manual click-through is needed
5. If filter Apply button is broken again, [#34617](https://github.com/apache/superset/issues/34617) regressed; downgrade or hold-back accordingly

Track Superset stable releases at <https://github.com/apache/superset/releases>. As of this note, 6.1.0rc3 was published 2026-05-01 and the stable cut typically follows within 2–4 weeks of the final rc.
