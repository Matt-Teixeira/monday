# CLAUDE.md

> ## Migration status — paradigm done; schedule not installed
>
> monday runs on the **fleet dev/release paradigm**. The spec is
> `~/apps/data_acquisition/docs/migration_CLAUDE.md` (Part 1 = conventions,
> Part 3 = migration checklist); the reference implementation is
> **data_acquisition**. Part 1 is copied into each app and drifts: when this
> file disagrees with the paradigm docs, **the paradigm docs win**.
>
> - **Dev clone** `~/apps/monday` (branch `DEV_docker`) is the only editable
>   tree. Image `monday:<username>`.
> - **Release copy** `/opt/apps/monday` is `build-release.sh` output: not a git
>   repo, never edit it or `git pull` in it. Image `monday:svc`. First release
>   on dev-acq-vm-1: `8844afb`, 2026-12-04. What is live:
>   `grep -E '^RELEASE_(SHA|AT)=' /opt/apps/monday/.env`.
> - **Branches:** `STAGING_docker` is fast-forwarded to `DEV_docker` by the
>   server orchestrator after a verified release. `PROD` is the pre-migration
>   production branch; it holds nothing `DEV_docker` lacks (audit 2026-12-22:
>   its `2ede79b`/`ca0c08c` are `96fe743`/`386b4df` here).
> - **The schedule was stopped on the old host only** (by Matt, 2026-08-19).
>   Production kept running monday from the `PROD` branch: its runs in
>   `stats.job_runs` (and `monday.rtt_feed_changes`) continue to 2026-12-03,
>   carried into the dev DB by that day's production seed. On dev-acq-vm-1
>   monday is **unscheduled by decision** (pg_manage_v2 host profile, 5.3.6,
>   dormant); a cron line is Matt's call.
> - **Cutover** below means the first scheduled run from the release copy,
>   verified against the *Schedule* baseline. It has not happened yet.

**monday** is a Node.js job runner that syncs Avante's Monday.com boards with
the staging database and Acumatica: it pulls equipment data from Acumatica's
API and `acumatica_rtt_feed` tables, pushes column updates / new items to
Monday.com boards (RTT-FEED, MMB/HHM customer workflow, tickets), and posts
Teams cards for ticket events. Run-once by design — each invocation runs one
named job and exits.

## Running a job

```bash
# dev (from ~/apps/monday), runs as you:
RUN_USER=<you> docker compose run --rm app node index.js <job_name>
# release (from /opt/apps/monday), runs as svc (the entrypoint's default):
docker compose run --rm app node index.js <job_name>
# print the job registry (the host has no node; run it in the container):
docker compose run --rm app node index.js list
```

Job registry lives in [index.js](index.js). Jobs and what they touch:

| Job | External effects |
|---|---|
| `process_new_additions` | **writes** Monday.com boards (move items, set columns) |
| `update_mmb_he_data`, `update_hhm_status`, `delta_update_rtt_feed`, `equipment_rtt`, `rtt_feed_all`, `update_hhm_status` | **write** Monday.com boards; some read Acumatica |
| `new_avconn_tickets` | posts Teams webhook cards — **dead process since 2026-04-21, do not schedule** |
| `export_csv` | read-only: Monday.com board reads + Acumatica login/read → CSVs in `files/` |
| `mapping_report` | local only: code reflection → md report in repo root |
| `rtt_feed_change_report [since]` | read-only: DB read of `monday.rtt_feed_changes` → CSV in repo root |
| `rtt_hhm_drift` | read-only: Monday.com board reads (RTT-FEED vs HHM workflow) → CSV in repo root |
| `inspect*`, `board_info*`, `group_coverage` | interactive/diagnostic; some write `data_outputs/` |

**Any job named in the schedule mutates Monday.com boards. For smoke tests use
`list`, `mapping_report`, or `export_csv` only.**

## Run record: `stats.job_runs` (NOT `util.app_run_logs`)

monday does not use the fleet's vendored file logger — `utils/logger/` is
**dead code here**. The only run record is one row per run in
**`stats.job_runs`** (shared table; data_acquisition writes it too), inserted
by `index.js` in a `finally` block: `app_name, job_name, run_datetime,
run_time_ms, status ('success'|'error'), error_message`. Console output is the
only other trace (captured by the cron `.out` files once scheduled).

A **killed run** (SIGTERM/SIGINT — docker stop, cron kill, Ctrl-C) also leaves
a row: `status='error'`, `error_message='<signal> received — run killed before
completion'`, exit code 1. Flush-once handlers in `index.js`; never regress to
exit-0-on-kill — the status/exit contract is what run-history consumers read.

```sql
SELECT job_name, run_datetime, status, error_message
FROM stats.job_runs WHERE app_name='monday'
ORDER BY run_datetime DESC LIMIT 20;
```

Decision 2026-08-25: **no schema change** to `stats.job_runs` for release
provenance. `build-release.sh` stamps `RELEASE_SHA` into the deployed `.env`
and `index.js` prints it on every boot line
(`[monday] job=<name> release_sha=<sha|dev-tree>`), which cron captures in the
per-job `.out` file. A scheduled run printing `dev-tree` means cron is running
the wrong copy. Check what production runs with:
`grep -E '^RELEASE_(SHA|AT)=' /opt/apps/monday/.env` and
`head -1 /opt/run-logs/monday/cron.<job>.out`.

`RELEASE_AT` (UTC, `YYYY-MM-DDTHH:MM:SSZ`, for the orchestrator's
release-drift view) is stamped beside `RELEASE_SHA` in the same block — the
`.env`'s mtime moves on any edit, copy or restore, so it is not a release
time. Neither key is ever set by hand; a dev `.env` has neither. `RELEASE_AT`
is not printed on the boot line. Readers grep the keys, never `source` the
`.env`. `preflight-check.sh` warns (from both the dev and release copy) when
the release `.env` has `RELEASE_SHA` but no `RELEASE_AT` (released before the
stamp existed — re-release) or a malformed one (edited by hand).

## Docker setup

As built (the same in the dev clone and the release copy):

- **Dockerfile** — `node:lts` + gosu; users `svc`/`jonathan-pope`/`matt-teixeira`
  from no-default ARGs `DOCKER_GID`, `UID_0/1/2` (a strength — keep);
  entrypoint **baked** via COPY; `ARG USER_ID` + `LABEL version="${USER_ID}"`
  (identity, not a version — code provenance is `RELEASE_SHA`).
- **entrypoint.sh** — gosu drop to `RUN_USER`, default `svc`. Repairs `files/`
  and `data_outputs/` while still root (only when root-owned): Docker creates a
  missing bind-mount source as root:root and `export_csv` dies writing there.
  A deliberately-chowned dir (the release copy's `files/` as svc:docker) is
  left alone.
- **docker-compose.yaml** — image `monday:${USER_ID}` (`monday:<username>` dev,
  `monday:svc` release); single `./:/workspace` mount with **in-tree**
  node_modules (the shared `/opt/resources/node_mod_cache/monday` mount is
  retired); run logs mount `${LOG_DIR}` onto `utils/logger/logs` (fleet
  standard: dev `./utils/logger/logs`, release `/opt/run-logs/monday`; only the
  dead `utils/` code writes there); `RUN_USER: ${RUN_USER:-}` so
  the entrypoint alone decides identity (svc unless a dev run passes it).
- **build.sh** — one in-tree `npm install` (throwaway node:lts container, as
  the calling user) + `docker compose build app`. Reads `USER_ID` by grep, not
  by sourcing (`.env` carries `$$` in Acumatica URIs that bash would mangle).
- **build-release.sh** — clean-tree-guarded (guard sits ABOVE the wipe) tar-pipe
  mirror to `/opt/apps/monday`; narrow excludes for the gitignored bulk
  (`files/`, `data_outputs/`, `*.csv`, `*.txt`, `acu-rtt-hhm-mapping-*.md`, …
  — verify changes by diffing `tar -tf`, never by eyeballing); recreates
  `files/` svc:docker 2775; applies `#RELEASE:` overrides; stamps
  `RELEASE_SHA` + `RELEASE_AT`; `.env` → 640; builds as svc with `HOME=/opt/apps/.svc-home`
  (never `/tmp` — the pilot's documented wart). `--allow-dirty` is the
  emergency override; commit instead.
- **preflight-check.sh** — validates the environment the next run will use:
  host dirs, docker, `pg_net`, `.env` keys, image `monday:${USER_ID}`,
  node_modules, then **authenticated** checks — PG from a sibling container on
  `pg_net` (never `docker exec pg_db psql`; loopback is trusted and passes with
  a wrong password) and a read-only Monday.com `me` query. Acumatica/Teams are
  presence-only by decision (a real Acumatica check would log into the prod
  ERP; `export_csv` smoke covers it). A clean run reports **zero warnings**.

## Environment

`.env` is gitignored; `.env.example` is the tracked record. DB access uses the
**`PGHOST` family** (`PGHOST=pg_db`, `PGDATABASE` = the host's DB name — `dev` on
dev-acq-vm-1, per the setup doc identity table — `PGUSER`, `PGPASSWORD`) via [utils/db/pg-pool.js](utils/db/pg-pool.js); compose sets
`PG_SSLMODE=verify-full` with `PG_SSL_PATH=/opt/resources/ssl/pg_ssl.crt`
(the pool fails closed without the certificate).

**Known warts — kept deliberately (decision 2026-08-25), handle with care:**

- `.env` also carries an **active `PG_*` block pointing at Azure PROD**
  (`PG_HOST=prod-avante-connected...`, `PG_DB=prod`). `pg-pool.js` falls back
  `PGHOST → PG_HOST`, so if the `PGHOST` line is ever removed the app silently
  aims at prod. Do not remove the `PGHOST` lines; do not "clean up" the PROD
  block without Matt's sign-off.
- [db/pgPool.js](db/pgPool.js) is an **unused** second pool hardwired to Azure
  PROD. Nothing requires it. Do not import it.
- `utils/` is mostly inherited dead code from the shared-utils era (mmb-rpp and
  reports SQL, vpn/, units/, config-processor/). Only `utils/db/pg-pool.js` is
  live. Cleanup is deferred until after cutover.

Secrets in `.env` (the app's database password, Monday API token, Acumatica
prod credentials, Teams webhooks) are live. The deployed copy goes mode 640 at
release. PostgreSQL: the app connects as its own role `monday_rw` (member of the
shared group `apps_rw`, not a superuser; server runbook 4.0.4), password in
root-only `/root/monday_rw_pw`. `pg_manage_v2/db/roles/apply-app-role.sh monday`
writes `PGUSER`/`PGPASSWORD` into the clone's `.env` (`--rotate`, `--rollback`);
`build-release.sh` carries them to the release copy. Never paste it by hand. There
is no rotation script on the dev server.

## Schedule (svc crontab)

The schedule is **host configuration, not app code** — it lives in the shared
svc crontab (`sudo crontab -u svc -e`, section `1. DAILY OR MORE FREQUENT`),
never installed from a file (that replaces the whole crontab and wipes other
apps). The block below is the record of monday's entries; cadences are the
historical ones (stopped on the old host 2026-08-19; production ran them until
at least 2026-12-03; unscheduled on dev-acq-vm-1 by decision). Host
cron runs UTC. Sub-minute `sleep`s stagger the three families that share the
:20/:50 minutes; `flock -n` skips a tick rather than queueing; single-`>`
`.out` files catch failures that happen before node starts (nothing else
records those).

```cron
# MONDAY # — PROCESS NEW ADDITIONS, EVERY 10 MIN
0,10,20,30,40,50 * * * * cd /opt/apps/monday && /usr/bin/flock -n /tmp/monday.process_new_additions.lock /usr/bin/docker compose run --rm -T app node index.js process_new_additions >/opt/run-logs/monday/cron.process_new_additions.out 2>&1

# MONDAY # — MMB HE DATA, EVERY 30 MIN AT :20/:50 (sleep 15: clear of process_new_additions in the same minute)
20,50 * * * * sleep 15 && cd /opt/apps/monday && /usr/bin/flock -n /tmp/monday.update_mmb_he_data.lock /usr/bin/docker compose run --rm -T app node index.js update_mmb_he_data >/opt/run-logs/monday/cron.update_mmb_he_data.out 2>&1

# MONDAY # — HHM STATUS, HOURLY AT :50 (sleep 30: third in the :50 minute)
50 * * * * sleep 30 && cd /opt/apps/monday && /usr/bin/flock -n /tmp/monday.update_hhm_status.lock /usr/bin/docker compose run --rm -T app node index.js update_hhm_status >/opt/run-logs/monday/cron.update_hhm_status.out 2>&1

# MONDAY # — RTT FEED DELTA, DAILY 04:20 UTC (sleep 30: third in that :20 minute)
20 4 * * * sleep 30 && cd /opt/apps/monday && /usr/bin/flock -n /tmp/monday.delta_update_rtt_feed.lock /usr/bin/docker compose run --rm -T app node index.js delta_update_rtt_feed >/opt/run-logs/monday/cron.delta_update_rtt_feed.out 2>&1

# MONDAY # — EQUIPMENT RTT, DAILY 07:25 UTC (sleep 30: clear of incident-engine's :25)
25 7 * * * sleep 30 && cd /opt/apps/monday && /usr/bin/flock -n /tmp/monday.equipment_rtt.lock /usr/bin/docker compose run --rm -T app node index.js equipment_rtt >/opt/run-logs/monday/cron.equipment_rtt.out 2>&1
```

`new_avconn_tickets` is deliberately absent — dead process since 2026-04-21.

Baseline (healthy week 2026-08-12→19): 1008 / 336 / 168 / 7 / 7 runs per
family, ≤1 error each. Post-cutover verification diffs `stats.job_runs`
against these numbers, plus `release_sha=<shipped sha>` on every boot line in
the `.out` files (never `dev-tree`). Expect a first-cycle surge while the
backlog since Aug 19 drains.
