# App Pipeline 360 — Design and Build Guide

> **End-to-end lineage and pipeline monitoring, from source to Strategy application.**
>
> This file is the reference for any coding assistant (Claude Code, GitHub Copilot) working on this repo.
> Read it fully before writing code. When something here conflicts with a guess, follow this file.
> When something is marked **CONFIRM**, do not assume. Ask, or make it configurable.

---

## 1. What we are building

A tool that answers these questions for every Strategy (MicroStrategy) application, in every environment (dev and prod):

1. **Lineage:** Which pipeline feeds this application? (ETLTool job → AutoSys jobs → Databricks job → Unity Catalog tables → cubes → application)
2. **Monitoring:** Did that pipeline run successfully today, and if not, where did it break and what is affected?
3. **Health:** Is the pipeline healthy right now? (late, stuck, slowing down, stale data, on hold too long)
4. **History and insights:** How often does it fail, where, why, and how long does recovery take?
5. **Operations (lower environments):** Rerun, hold, release or kill pipeline jobs from one place, with guardrails and a full audit trail.

**Example of the final output**

| Application | Cube | MSTR AutoSys job | Databricks job | DBX AutoSys job | ETLTool job | ETLTool AutoSys job | Today |
|---|---|---|---|---|---|---|---|
| Sales Dashboard | Sales Summary | `MSTR_SLS_CUBE_REFRESH` | 4521 | `DBX_SLS_LOAD` | 778 | `ETLTOOL_SLS_EXTRACT` | ❌ Failed at DBX |

---

## 2. Terms used in this file

| Term | Meaning |
|---|---|
| **ETLTool** | Generic name used in this repo for our in-house ETL tool. Loads on-prem sources to S3. Called from AutoSys with an execute command and an **ETLTool job ID**. |
| **AutoSys** | Enterprise scheduler. Orchestrates the **entire** chain today. |
| **JIL** | AutoSys Job Information Language. The job definitions. **This is the backbone of the lineage.** |
| **POJO** | Java program called by AutoSys. It triggers a Databricks job using a **Databricks job ID**. |
| **MSTR job** | AutoSys job that runs a Python script to refresh Strategy cubes. It passes **cube IDs** or **event IDs**. |
| **Event** | Strategy event object. Triggering it runs every subscription on an event-based schedule tied to that event. |
| **Application** | The final Strategy application / dashboard / dossier that business users open. |

---

## 3. End-to-end flow (as it runs today)

```
On-prem source
   │  (ETLTool job ID, called from AutoSys)
   ▼
ETLTool ──► S3 landing path
   │
   ▼  AutoSys condition: success(ETLTool job)
AutoSys job ──► POJO ──► Databricks job (job ID)
   │                         │
   │                         ▼
   │                 Unity Catalog tables
   ▼  AutoSys condition: success(DBX job)
AutoSys job ──► Python script ──► Strategy cube refresh
                                  (cube ID, or event ID → schedule → subscriptions → cubes)
                                         │
                                         ▼
                              Strategy datasets → Applications
```

**Core principle:** AutoSys orchestrates everything, so the JIL holds almost all the links:

| JIL job type | What its `command` line gives us | Resolves to |
|---|---|---|
| ETLTool job | ETLTool job ID | ETLTool job (source, S3 path in a later phase) |
| POJO job | Databricks job ID | Databricks job → UC tables |
| MSTR job | Cube ID(s) or event ID(s) | Cubes (directly, or via event) |
| Any job | `condition`, `box_name` | Order and dependency between jobs |

The only parts **not** in the JIL are:
- Event ID → cubes (resolve inside Strategy, see §6.4)
- Cube → application (from our existing MSTR lineage, see §6.5)

---

## 4. Architecture

```
┌───────────────────────── COLLECT ─────────────────────────┐
│ AutoSys JIL export   Databricks APIs     Strategy (mstrio) │
│ AutoSys run status   + system tables     + existing MSTR   │
│                                            lineage tables   │
└──────────────┬───────────────┬──────────────────┬─────────┘
               ▼               ▼                  ▼
┌───────────────────────── PARSE / RESOLVE ──────────────────┐
│ JIL parser → job + condition records                       │
│ Command classifier → ETLTool / POJO / MSTR / OTHER + IDs       │
│ Resolvers: DBX job → tables, event → cubes, cube → apps    │
└──────────────────────────────┬─────────────────────────────┘
                               ▼
┌───────────────────────── STORE (Unity Catalog, Delta) ─────┐
│ lineage_node · lineage_edge · autosys_job · run_event      │
│ app_pipeline (materialized) · unresolved_item              │
└──────────────────────────────┬─────────────────────────────┘
                               ▼
┌───────────────────────── ANALYZE ──────────────────────────┐
│ Health checks · Failure history · Baselines · Insights     │
└──────────────────────────────┬─────────────────────────────┘
                               ▼
┌───────────────────────── SERVE ────────────────────────────┐
│ FastAPI backend  →  React UI (or Databricks App)           │
│ Env switcher: dev | prod                                   │
│ Views: App Pipeline · Daily Status · Impact · Root Cause · │
│        Health · Failures · Insights · Operations (dev)     │
└──────────────────────────────┬─────────────────────────────┘
                               ▼
┌───────────────────────── ACT (dev only by default) ────────┐
│ Action service → policy check → preview → confirm →        │
│ executor (AutoSys sendevent / Databricks / Strategy) →     │
│ action_audit                                               │
└────────────────────────────────────────────────────────────┘
```

**Runtime**

- Everything is environment-aware. Every table has an `env` column, and every collector, check and action takes `env` as input (see §9).
- Collectors and graph build run as Databricks jobs, deployed with **Databricks Asset Bundles** (same as our existing MSTR lineage).
- Lineage refresh: weekly (matches the existing MSTR lineage) plus on demand.
- Run monitoring refresh: every 10–15 minutes during the batch window. **CONFIRM** the batch window.
- All tables live in one UC schema, e.g. `<catalog>.app_pipeline_360`.

---

## 5. Data model

Use stable, readable node IDs with a type prefix. Every edge and run record refers to these IDs.

| Node type | ID format | Example |
|---|---|---|
| AutoSys job | `autosys:<job_name>` | `autosys:DBX_SLS_LOAD` |
| ETLTool job | `etltool:<etltool_job_id>` | `etltool:778` |
| Databricks job | `dbx_job:<job_id>` | `dbx_job:4521` |
| UC table | `uc_table:<catalog.schema.table>` | `uc_table:prod.sales.sls_summary` |
| Strategy event | `mstr_event:<event_id>` | `mstr_event:9F1A...` |
| Strategy schedule | `mstr_schedule:<schedule_id>` | |
| Strategy subscription | `mstr_sub:<project_id>:<subscription_id>` | |
| Strategy cube | `mstr_cube:<project_id>:<cube_id>` | |
| Strategy application | `mstr_app:<project_id>:<object_id>` | |

### 5.1 Tables

**`lineage_node`**
| Column | Type | Notes |
|---|---|---|
| node_id | string | PK, format above |
| node_type | string | `AUTOSYS_JOB`, `ETLTOOL_JOB`, `DBX_JOB`, `UC_TABLE`, `MSTR_EVENT`, `MSTR_SCHEDULE`, `MSTR_SUBSCRIPTION`, `MSTR_CUBE`, `MSTR_APP` |
| name | string | Display name |
| system | string | `AUTOSYS`, `ETLTOOL`, `DATABRICKS`, `STRATEGY` |
| attributes | map<string,string> | Owner, machine, project name, etc. |
| last_seen_at | timestamp | Set on every refresh; used to detect removed objects |

**`lineage_edge`**
| Column | Type | Notes |
|---|---|---|
| from_node_id | string | Upstream |
| to_node_id | string | Downstream |
| edge_type | string | See list below |
| source_of_truth | string | `JIL`, `DBX_LINEAGE`, `DBX_API`, `MSTR_API`, `MSTR_LINEAGE`, `MANUAL` |
| last_seen_at | timestamp | |

Edge types:
- `AUTOSYS_DEPENDS_ON` — job → job, from `condition` (stored upstream → downstream)
- `AUTOSYS_IN_BOX` — box → child job
- `RUNS_ETLTOOL` — AutoSys job → ETLTool job
- `RUNS_DBX_JOB` — AutoSys job → Databricks job
- `WRITES_TABLE` — Databricks job → UC table
- `REFRESHES_CUBE` — AutoSys job → cube (direct cube ID)
- `TRIGGERS_EVENT` — AutoSys job → event
- `EVENT_SCHEDULE` — event → schedule
- `SCHEDULE_SUBSCRIPTION` — schedule → subscription
- `SUBSCRIPTION_TARGET` — subscription → cube
- `CUBE_READS_TABLE` — UC table → cube (from existing MSTR lineage; used for cross-checks)
- `FEEDS_APP` — cube → application (from existing MSTR lineage)

**`autosys_job`** — raw parsed JIL, one row per job
`job_name, job_type, box_name, command, machine, owner, condition_raw, date_conditions, start_times, run_calendar, description, job_class (ETLTOOL|POJO|MSTR|OTHER), extracted_ids (array<string>), parse_warnings (array<string>), jil_extracted_at`

**`run_event`** — one row per run of any node
`node_id, run_id, batch_id, business_date, status, start_time, end_time, duration_sec, error_message, source_system, collected_at`

Status values (normalized): `SUCCESS`, `FAILURE`, `RUNNING`, `NOT_STARTED`, `ON_HOLD`, `ON_ICE`, `TERMINATED`, `SKIPPED`.

**`app_pipeline`** — materialized result for the UI, one row per application × pipeline job
`app_node_id, app_name, cube_node_id, job_node_id, job_class, hop_order, path (array<string>)`

**`unresolved_item`** — anything we could not link. **Never drop these silently.**
`item_type, item_ref, reason, detected_at`
Examples: MSTR job with no parsable cube/event ID; cube with no AutoSys owner; event with no schedules.

### 5.2 Environment key

- **Every table above and below has an `env` column** (`dev`, `prod`). Primary keys become `(env, node_id)`, `(env, from_node_id, to_node_id, edge_type)` and so on.
- Node IDs stay the same across environments (`autosys:DBX_SLS_LOAD`), so dev and prod can be compared directly.

### 5.3 Operations, health and history tables

**`run_event`** — add these columns to the table in §5.1:
`env, attempt_no, failure_category, error_excerpt, std_err_path, triggered_by (SCHEDULE | APP_PIPELINE_360 | MANUAL_OTHER)`

**`action_audit`** — one row per action request. Written **before** execution and updated after.
`action_id (uuid), env, requested_by, requested_at, action_type, target_node_id, preview (json: downstream jobs + affected apps), reason, approved_by, executed_at, executor, command_or_api_call (no secrets), result_status, result_message, dry_run (bool)`

**`health_result`** — one row per check, per node, per evaluation
`env, node_id, check_name, status (OK | WARN | FAIL), observed_value, threshold, message, evaluated_at`

**`pipeline_baseline`** — rolling statistics per job, recomputed daily
`env, node_id, window_days, runs, success_rate, p50_duration_sec, p90_duration_sec, p95_duration_sec, usual_start_time, computed_at`

**`failure_record`** — one row per failure, enriched for history
`env, node_id, run_id, business_date, failed_at, hop (ETLTOOL | DBX | MSTR | OTHER), failure_category, error_excerpt, recovered_at, recovery_method (AUTO_RETRY | RERUN | MANUAL_FIX | SKIPPED), time_to_recover_min, affected_app_count`

**`jil_change_log`** — differences between consecutive daily JIL exports
`env, job_name, change_type (ADDED | REMOVED | MODIFIED), attribute, old_value, new_value, detected_on`

---

## 6. How to build each link

### 6.1 AutoSys: JIL export and parsing

**Extract**

```bash
autorep -J ALL -q > jil_export_<yyyymmdd>.jil
```

- `-q` outputs the job definitions in JIL format. **CONFIRM** with the AutoSys admin which instance(s) to export and whether a service account can run this, or whether they will drop the file to S3 on a schedule.
- Land the raw file in a UC Volume. Keep every daily copy for change history.

**Parse rules**

- A job starts at `insert_job: <name>`; attributes follow as `key: value` until the next `insert_job`.
- One line can hold more than one attribute (e.g. `insert_job: X   job_type: CMD`). Split on known attribute keys, not on newlines only.
- Skip comments (`/* ... */`) and blank lines.
- Values can be quoted; strip outer quotes only.
- Keep unknown attributes in a map. Do not fail on them.

**Dependencies**

A job's upstream jobs = jobs in its own `condition` **plus** jobs in the `condition` of every parent box (recursively), because a job inside a box cannot start until its box starts.

Condition grammar to support:
- Status functions, long and short form: `success()/s()`, `failure()/f()`, `done()/d()`, `notrunning()/n()`, `terminated()/t()`, `exitcode()/e()`
- Operators: `&`, `AND`, `|`, `OR`, and parentheses
- Cross-instance: `s(JOB_NAME^INS)` → store instance as a node attribute
- Look-back: `s(JOB_NAME, 03.30)` → strip the look-back for lineage, keep it in `attributes`
- Global variables `v(NAME) = "X"` → not a job dependency; record it, do not create an edge

For lineage, every job referenced in a condition becomes an `AUTOSYS_DEPENDS_ON` edge, whatever the status function. Store the function (`s`, `d`, `f`…) on the edge attributes so the UI can show "runs on success" vs "runs when done".

**Example**

```
insert_job: ETLTOOL_SLS_EXTRACT   job_type: CMD
box_name: BX_SLS_DAILY
command: /apps/etltool/bin/etltool_execute.sh -j 778
machine: etl_host_placeholder

insert_job: DBX_SLS_LOAD   job_type: CMD
box_name: BX_SLS_DAILY
command: java -cp dbx-trigger.jar com.example.DbxTrigger --jobId 4521
condition: s(ETLTOOL_SLS_EXTRACT)

insert_job: MSTR_SLS_CUBE_REFRESH   job_type: CMD
box_name: BX_SLS_DAILY
command: python3 /apps/mstr/refresh_cube.py --cube_id ABC123 --project_id P01
condition: s(DBX_SLS_LOAD)
```

Expected edges:
`autosys:ETLTOOL_SLS_EXTRACT → autosys:DBX_SLS_LOAD → autosys:MSTR_SLS_CUBE_REFRESH`
`autosys:ETLTOOL_SLS_EXTRACT → etltool:778`
`autosys:DBX_SLS_LOAD → dbx_job:4521`
`autosys:MSTR_SLS_CUBE_REFRESH → mstr_cube:P01:ABC123`

### 6.2 Command classification (config-driven)

The exact command formats are **CONFIRM** items. Do not hard-code them. Put regex patterns in `config/command_patterns.yaml`:

```yaml
etltool:
  match: 'etltool_execute'               # placeholder — replace with real ETLTool command signature
  id_patterns:
    - '-j\s+(\d+)'
pojo:
  match: 'java .*DbxTrigger'         # placeholder
  id_patterns:
    - '--jobId\s+(\d+)'
  # If the job ID lives in a properties file passed to the POJO,
  # set props_file_pattern and read the ID from that file instead.
  props_file_pattern: '--config\s+(\S+)'
  props_key: 'databricks.job.id'
mstr:
  match: 'refresh_cube\.py|trigger_event\.py'   # placeholder
  cube_id_patterns:
    - '--cube_id\s+([0-9A-F]{32})'
  event_id_patterns:
    - '--event_id\s+([0-9A-F]{32})'
  project_id_patterns:
    - '--project_id\s+(\S+)'
```

Rules:
- A command can carry **several** IDs (e.g. a comma-separated cube list). Return all of them.
- If a job matches a class but no ID is found → write to `unresolved_item`.
- If the ID is inside a script or config file that the command points to (not on the command line), read that file. Keep a reader per class.
- Run the classifier against the full JIL and report counts per class before building edges. This is the first sanity check.

### 6.3 Databricks: job → tables, and run status

**Job details:** Jobs API `GET /api/2.2/jobs/get?job_id=<id>` → job name, tasks, notebook paths. (2.1 also works.)

**Tables written by the job:** query `system.access.table_lineage`.
- Use `entity_metadata.job_info.job_id`. The older `entity_type` / `entity_id` / `entity_run_id` columns are **deprecated**.
- Always filter on `event_date` (partition column).
- A write = `target_table_full_name IS NOT NULL`. Also read `target_path` / `source_path` for S3 locations (this can link ETLTool's S3 landing path to the tables later).
- The lineage system table keeps about one year of data, so jobs that have not run in that window will show no tables → `unresolved_item`.

```sql
SELECT DISTINCT
  entity_metadata.job_info.job_id AS job_id,
  source_table_full_name, source_path,
  target_table_full_name, target_path
FROM system.access.table_lineage
WHERE event_date >= date_sub(current_date(), 30)
  AND entity_metadata.job_info.job_id = :job_id
  AND target_table_full_name IS NOT NULL
```

**Run status:** `system.lakeflow.job_run_timeline` (or Jobs API `runs/list`). Map result states to the normalized status list in §5.1.

### 6.4 Strategy: cube ID or event ID → cubes

**Direct cube ID** → create `REFRESHES_CUBE` edge. Look up cube name and project with mstrio-py.

**Event ID** → the cube is not named directly. Resolve the chain:

```
event → event-based schedule(s) → subscription(s) on that schedule → content of each subscription (cube)
```

Automated (primary):
- Use mstrio-py: list events, list schedules (keep event-based ones and read the event they point to), `SubscriptionManager(...).list_subscriptions()` per project, then read each subscription's `schedules` and `contents`.
- Keep only cube refresh / cache update subscriptions for `SUBSCRIPTION_TARGET` edges. Store other subscription types as nodes but flag them (they are deliveries, not data refreshes).
- Loop over **all projects**. Schedules and events are environment-level; subscriptions are project-level.
- **Verify exact class, method and attribute names against the installed mstrio-py version before coding.** Do not guess field names.

Manual validation (for spot checks and for anything unresolved):
- In Workstation, right-click a schedule or an Intelligent Cube → **View > Dependent Subscriptions**. Use this to confirm the automated result for a sample of events.

### 6.5 Strategy: cube → application

Reuse the existing MSTR lineage output (Shared Reports apps → datasets → attributes/metrics → tables). Do not rebuild it.
- `FEEDS_APP` edges come from its app → dataset mapping.
- `CUBE_READS_TABLE` edges come from its dataset → table mapping.

**Cross-check (data quality rule):** for each `DBX job → MSTR job` dependency, the tables the Databricks job writes should overlap with the tables the cube reads. If there is no overlap, flag it — either the AutoSys dependency is wrong or a lineage link is missing.

### 6.6 ETLTool (phase 2)

Phase 1 only needs the ETLTool job ID from the JIL.
Phase 2: read ETLTool config / control tables or its metadata repository to add `source system → ETLTool job → S3 path` and match the S3 path to `source_path` in Databricks lineage. **CONFIRM** what ETLTool exposes.

---

## 7. Building "Application → Pipeline"

Walk backward from each application:

1. `mstr_app` → cubes via `FEEDS_APP` (reverse).
2. Cube → AutoSys MSTR job(s) via `REFRESHES_CUBE`, or via `SUBSCRIPTION_TARGET ← SCHEDULE_SUBSCRIPTION ← EVENT_SCHEDULE ← TRIGGERS_EVENT`.
3. From each MSTR job, walk `AUTOSYS_DEPENDS_ON` upstream (include parent box conditions) until there are no more upstream jobs.
4. For each job on the path, attach its resolved target (`etltool:`, `dbx_job:`, `mstr_cube:`).
5. Write rows to `app_pipeline`.

Rules:
- **Many-to-many:** one cube can feed many apps; one DBX job can feed many cubes. The traversal must handle shared nodes and must not duplicate rows.
- **Cycle guard:** keep a visited set. AutoSys definitions can contain loops through `d()` / `n()` conditions.
- **Depth limit:** stop at a configurable depth (default 25) and log a warning.
- **No AutoSys owner:** cubes refreshed only by Strategy time-based schedules → `unresolved_item` with reason `NO_AUTOSYS_OWNER`.
- **Live-connect datasets (no cube):** link app → UC tables → Databricks job via `WRITES_TABLE`, then to the AutoSys job via `RUNS_DBX_JOB`.

---

## 8. Monitoring

### 8.1 Run collection

| System | Source | Key |
|---|---|---|
| AutoSys | `autorep -J <job> -d` / AutoSys web services / AutoSys DB views (**CONFIRM** which is allowed) | job name + run number |
| Databricks | `system.lakeflow.job_run_timeline` | job_id + run_id |
| Strategy | Subscription last-run status and cube last-update time via mstrio-py | subscription ID / cube ID |

### 8.2 Batch correlation

- **Phase 1:** correlate by `business_date` + job name. Good enough for a daily batch.
- **Phase 3 (recommended change):** AutoSys passes a `batch_id` (business date + AutoSys run number) to the POJO; the POJO passes it to Databricks as a job parameter and writes the returned Databricks `run_id` to its log/stdout; the MSTR script logs the same `batch_id`. This gives an exact trace for one run across all systems.

### 8.3 Status roll-up per application

For an app on a business date:
- **Green** — every job on its path succeeded and the cube refreshed after the last upstream job ended.
- **Amber** — still running, or finished after the SLA time.
- **Red** — any job on the path failed, was terminated, or is on hold/ice past its expected start.
- **Grey** — no run expected today (run calendar / date conditions).

SLA per app is a config table: `app_node_id, sla_time, timezone, owner_email`. **CONFIRM** SLAs with the business.

---

## 9. Environments

We run in **dev** and **prod**. Environments are defined in config, not in code, so adding one (e.g. QA/test) is just a new config block. **CONFIRM** the final list of environments.

| | dev | prod |
|---|---|---|
| Lineage | ✅ | ✅ |
| Monitoring, health, history, insights | ✅ | ✅ |
| Operations (rerun, hold, kill, …) | ✅ allowed, with guardrails | ❌ read-only by default |

**`config/environments.yaml`** (placeholders only)

```yaml
dev:
  autosys_instance: DEV_INSTANCE_PLACEHOLDER
  autosys_executor: rest            # rest | cli — CONFIRM what is available
  databricks_host: https://dev-workspace-placeholder.cloud.databricks.com
  databricks_secret_scope: app360-dev
  mstr_base_url: https://mstr-dev-placeholder/MicroStrategyLibrary
  uc_catalog: dev_catalog_placeholder
  actions_enabled: true
  allowed_job_prefixes: ["ETLTOOL_", "DBX_", "MSTR_"]   # actions limited to these
prod:
  autosys_instance: PRD_INSTANCE_PLACEHOLDER
  databricks_host: https://prod-workspace-placeholder.cloud.databricks.com
  databricks_secret_scope: app360-prod
  mstr_base_url: https://mstr-prod-placeholder/MicroStrategyLibrary
  uc_catalog: prod_catalog_placeholder
  actions_enabled: false
```

**Deployment**

- One Asset Bundle with two targets: `dev` and `prod`. Each target collects its own environment's data into its own catalog with its own service principal.
- The UI has an environment switcher. The prod deployment runs with `actions_enabled: false`; the Operations view is hidden there.
- **Env compare** (§12) needs read access to both environments' tables. Use a read-only cross-catalog grant or Delta Sharing. **CONFIRM** with the platform team which is allowed.
- Never use one environment's credentials against another environment.

---

## 10. Pipeline operations (lower environments)

### 10.1 Principle: act through AutoSys

AutoSys owns orchestration. **Default every action to AutoSys** so its status stays correct and downstream jobs start through their normal conditions.
If you trigger Databricks or Strategy directly, AutoSys does not know about it: downstream jobs won't start and the statuses won't match. Allow direct actions only for debugging, and flag them in the audit.

### 10.2 Supported actions

| Action | System | How | Notes |
|---|---|---|---|
| Rerun a job now | AutoSys | `sendevent -E FORCE_STARTJOB -J <job>` | Starts even if conditions are not met. Downstream jobs follow through their conditions. |
| Start a job (respect conditions) | AutoSys | `sendevent -E STARTJOB -J <job>` | |
| Rerun from a point | AutoSys | Force-start the chosen job | Preview must list every downstream job that will run. |
| Put on hold / release | AutoSys | `JOB_ON_HOLD` / `JOB_OFF_HOLD` | On release, the job runs if its conditions are met. |
| Put on ice / release | AutoSys | `JOB_ON_ICE` / `JOB_OFF_ICE` | On ice = treated as success for dependents. Show this warning. |
| Kill a running job | AutoSys | `sendevent -E KILLJOB -J <job>` | |
| Mark as success (skip) | AutoSys | `sendevent -E CHANGE_STATUS -s SUCCESS -J <job>` | Requires a reason. Triggers downstream jobs. |
| Repair a failed Databricks run | Databricks | Jobs API `POST /api/2.2/jobs/runs/repair` (rerun failed tasks only) | Debug only. AutoSys is not updated. |
| Re-trigger a Strategy event | Strategy | mstrio-py event trigger | Debug only. Verify the method name in the installed version. |
| Republish a cube | Strategy | mstrio-py cube publish | Debug only. Verify the method name in the installed version. |

`sendevent` runs on a machine with the AutoSys client, or through AutoSys REST web services. **CONFIRM** which one we can use, and under which service account.

### 10.3 Action flow (every action, no exceptions)

1. **Request** — user picks a job and an action in the Operations view.
2. **Policy check** — deny unless all of these are true: `actions_enabled` for the env, the user's role allows the action, the job matches `allowed_job_prefixes`, and the action is allowed in `config/action_policy.yaml`.
3. **Preview** — show the job, its current status, the downstream jobs that will run, and the applications affected (from the lineage graph). For a box job, list every child job.
4. **Confirm** — the user types or clicks to confirm. `CHANGE_STATUS`, `KILLJOB` and `JOB_ON_ICE` also require a reason.
5. **Audit (before)** — write the `action_audit` row with status `PENDING`.
6. **Execute** — through the executor for that env, using that env's service account.
7. **Audit (after)** — update the result. Then poll the job status and link the new run in `run_event` with `triggered_by = APP_PIPELINE_360`.

Also support:
- **Dry run** — runs steps 1–3 and logs the action with `dry_run = true`, without executing.
- **Idempotency** — the same `action_id` is never executed twice. Block a second rerun on a job that is already `RUNNING`.

### 10.4 Service accounts and access

Users never run AutoSys, Databricks or Strategy commands with their own credentials. They sign in to the app with SSO (AD groups map to `viewer` / `operator` / `admin`), and the app executes the action with **one service account per environment**. `action_audit` records both the real user and the service account, because AutoSys only sees the service account.

| System | dev | prod |
|---|---|---|
| AutoSys | Service ID with **execute** rights on allowed job prefixes only (e.g. `ETLTOOL_*`, `DBX_*`, `MSTR_*`). No rights to change job definitions. | **Read-only** ID for `autorep` / status. No execute rights. |
| Databricks | Service principal: read system tables + run/repair allowed jobs | Service principal: read only |
| Strategy | Service account: read metadata, trigger events, publish cubes | Service account: read only |

- Enforce the job-prefix limit **in AutoSys security (EEM policies) too**, not only in the app.
- The job still runs as the `owner` in its JIL. The service ID only sends the event.
- Credentials live in a vault / Databricks secret scope, are rotated on the company schedule, and never appear in code or logs.
- **Demo / until service IDs exist:** run Operations in dry-run mode (`executor: dry_run` in `environments.yaml`). The full flow (policy check, preview, confirm, audit) works; nothing is sent to AutoSys.

**`config/action_policy.yaml`** example

```yaml
roles:
  viewer:   []
  operator: [FORCE_STARTJOB, STARTJOB, JOB_ON_HOLD, JOB_OFF_HOLD]
  admin:    [FORCE_STARTJOB, STARTJOB, JOB_ON_HOLD, JOB_OFF_HOLD,
             JOB_ON_ICE, JOB_OFF_ICE, KILLJOB, CHANGE_STATUS,
             DBX_REPAIR, MSTR_EVENT_TRIGGER, MSTR_CUBE_PUBLISH]
require_reason: [CHANGE_STATUS, KILLJOB, JOB_ON_ICE]
max_actions_per_user_per_hour: 20
```

---

## 11. Health checks

Run after each run-status refresh. Thresholds live in `config/health_rules.yaml`, with these defaults:

| Check | Rule (default) | Status |
|---|---|---|
| Last run failed | Latest run is `FAILURE` / `TERMINATED` | FAIL |
| Late start | Not started 30 min after its usual start time (`start_times`, or history p90) | WARN |
| Stuck / long running | Running longer than p95 duration × 1.5 | WARN → FAIL at × 2 |
| Slowing down | Average of the last 5 runs > 30-day p50 × 1.3 | WARN |
| Low success rate | 7-day success rate < 90% | WARN; < 75% FAIL |
| On hold / on ice too long | More than 24 hours | WARN |
| Stale table | UC table `last_altered` older than its expected refresh | FAIL |
| Stale cube | Cube last refresh is older than the last update of its upstream tables | WARN |
| Row count change | Rows written differ by more than ±50% from the 7-day average (from Delta table history) | WARN |
| Broken dependency | `condition` refers to a job that no longer exists in the JIL | FAIL |

**Roll-up:** a pipeline is **Unhealthy** if any check is FAIL, **At risk** if any check is WARN, otherwise **Healthy**. An application takes the worst status of its pipeline.

---

## 12. Failure history and insights

### 12.1 Failure history

- Keep `run_event` for at least 13 months, so year-over-year patterns (month-end, year-end) are visible.
- Fill `error_excerpt` from the job's `std_err_file` (path from the JIL), the Databricks run output, or the Strategy subscription log. **CONFIRM** we can read the AutoSys log paths.
- **Categorize failures with rules first** (regex on the error text in `config/failure_categories.yaml`):

| Category | Example signals |
|---|---|
| `TIMEOUT` | "timed out", "max run time" |
| `PERMISSION` | "access denied", "permission", "403" |
| `SOURCE_MISSING` | "file not found", "no such file", S3 404 |
| `DEPENDENCY` | upstream failed, condition not met |
| `COMPUTE` | cluster start failure, out of memory, driver lost |
| `DATA_QUALITY` | schema mismatch, null key, constraint violation |
| `MSTR_CUBE` | cube busy, publish failed, subscription error |
| `UNKNOWN` | no rule matched → review and add a rule |

An optional later step: summarize long error logs with an LLM endpoint. Rules stay the source of truth for categories.

**History metrics:** failures by pipeline, hop and category; mean time to recover (MTTR); repeat failures (same job, same category within 7 days); first failing hop per incident.

### 12.2 Insights

| Insight | What it shows | Source |
|---|---|---|
| Flaky jobs | Jobs that often fail and then pass on rerun | `run_event`, `action_audit` |
| Slowing pipelines | Duration trending up over 30/90 days | `pipeline_baseline` |
| SLA risk | Expected finish time for today (current progress + historical durations) vs SLA | `run_event`, `pipeline_baseline`, SLA config |
| Critical path | Longest chain of jobs for each application | Lineage graph + durations |
| Orphans | AutoSys jobs that feed no application; cubes with no application; apps with no AutoSys owner | Lineage graph |
| Env drift | Dev vs prod differences: missing jobs, changed commands/conditions, different Databricks job IDs | JIL per env |
| Change impact | Failures that started right after a JIL change | `jil_change_log` + `failure_record` |
| Cost per pipeline | Databricks cost per job, rolled up per application | `system.billing.usage` (`usage_metadata.job_id`) |
| Rerun activity | Who reran what, how often, and whether it fixed the problem | `action_audit` |

---

## 13. UI views

1. **App Pipeline** — pick an application, see its full chain as a left-to-right flow with each job's latest status.
2. **Daily Status** — one row per application for a business date, color-coded per hop.
3. **Impact** — pick any job/table/cube: "these N cubes and M applications are affected."
4. **Root Cause** — start from a red application, highlight the first failed or late hop.
5. **Unresolved** — everything in `unresolved_item`, grouped by reason, so the team can fix gaps.
6. **Health** — every pipeline as Healthy / At risk / Unhealthy, with the checks that failed.
7. **Failure History** — failures over time, by hop and category, MTTR, and top 10 repeat offenders. Drill into one run to see the error excerpt.
8. **Insights** — the cards from §12.2.
9. **Env Compare** — dev vs prod drift for a pipeline or the whole JIL.
10. **Operations (dev only)** — job actions with preview, confirmation and live status. Includes the action history from `action_audit`.

Every view shows the current environment clearly (e.g. a colored banner: green for dev, red for prod).

Do not use Mermaid for diagrams in the UI or docs. Use a graph component (e.g. React Flow) or plain HTML/SVG.

---

## 14. Repo layout

```
app-pipeline-360/
├── README.md
├── docs/app-pipeline-360-design.md      ← this file
├── config/
│   ├── environments.yaml                ← §9
│   ├── action_policy.yaml               ← §10
│   ├── health_rules.yaml                ← §11
│   ├── failure_categories.yaml          ← §12
│   ├── command_patterns.yaml
│   ├── app_sla.yaml
│   └── settings.yaml                    ← schema names, depth limit, refresh windows
├── src/
│   ├── collectors/
│   │   ├── autosys_jil.py               ← load JIL export from Volume
│   │   ├── autosys_runs.py
│   │   ├── databricks_jobs.py
│   │   ├── databricks_lineage.py
│   │   ├── mstr_objects.py              ← cubes, events, schedules, subscriptions
│   │   └── mstr_lineage_reader.py       ← reads existing MSTR lineage tables
│   ├── parsers/
│   │   ├── jil_parser.py
│   │   ├── condition_parser.py
│   │   └── command_classifier.py
│   ├── graph/
│   │   ├── build_edges.py
│   │   ├── app_pipeline.py              ← §7 traversal
│   │   └── checks.py                    ← §6.5 cross-check, unresolved items
│   ├── monitoring/
│   │   ├── run_status.py
│   │   └── rollup.py
│   ├── health/
│   │   ├── baselines.py                 ← pipeline_baseline
│   │   └── checks.py                    ← §11 rules
│   ├── history/
│   │   ├── failure_records.py
│   │   └── categorize.py                ← §12.1 rules
│   ├── insights/
│   │   ├── flaky_slow.py
│   │   ├── sla_risk.py
│   │   ├── env_drift.py
│   │   ├── jil_diff.py                  ← jil_change_log
│   │   └── cost.py
│   ├── actions/
│   │   ├── action_service.py            ← the ONLY entry point for actions
│   │   ├── policy.py
│   │   ├── preview.py
│   │   ├── audit.py
│   │   └── executors/
│   │       ├── autosys_executor.py      ← sendevent (REST or CLI)
│   │       ├── databricks_executor.py   ← runs/repair
│   │       └── mstr_executor.py         ← event trigger, cube publish
│   └── api/                             ← FastAPI
├── ui/                                  ← React
├── tests/
│   ├── fixtures/sample.jil              ← placeholder jobs only
│   ├── test_jil_parser.py
│   ├── test_condition_parser.py
│   ├── test_command_classifier.py
│   ├── test_app_pipeline.py
│   ├── test_policy.py                   ← prod is always denied when actions_enabled=false
│   ├── test_health_checks.py
│   └── test_categorize.py
└── databricks.yml                       ← Asset Bundle
```

---

## 15. Coding rules (must follow)

- **No real names anywhere** in code, tests, fixtures or docs: no real company, client, person, server or job names, and no real credentials. Use placeholders such as `service_account_placeholder`, `password_placeholder`, `etl_host_placeholder`.
- Secrets come from a Databricks secret scope or environment variables. Never commit them.
- **Strategy REST calls:** always use `requests.Session()`. After login set `session.headers.update({"X-MSTR-AuthToken": token})`. Base URL stops at the Library path (e.g. `/MicroStrategyLibrary`, set per env in config); append `/api` in code. Log out in a `finally` block. Login mode 1 = standard, 16 = LDAP.
- Strategy responses can be a dict `{"result": [...]}` or a bare list. Handle both.
- Prefer mstrio-py over raw REST where it covers the need.
- Parsers must be pure functions with unit tests. The JIL parser must never crash on one bad job; log it to `parse_warnings` and continue.
- All table writes are idempotent `MERGE`s keyed on node/edge IDs. Set `last_seen_at` on every run; do not hard-delete — mark stale rows.
- Every link the code cannot resolve goes to `unresolved_item` with a clear reason.

**Environment and action safety**

- Every function that reads or writes takes `env` explicitly. No default environment. Never infer the env from a hostname.
- **Deny by default.** Actions run only when `actions_enabled` is true for the env **and** the policy allows it. With the default config, prod is read-only.
- All actions go through `actions/action_service.py`. UI and API code must never call `sendevent`, Databricks or Strategy APIs directly.
- Write the `action_audit` row **before** executing. If the audit write fails, do not execute.
- Never log secrets, tokens or full credentials in `action_audit` or anywhere else.
- Never execute an action on a box job without listing its child jobs in the preview.
- No bulk actions (more than one job per request) in the first release.

---

## 16. Delivery phases

| Phase | Scope | Done when |
|---|---|---|
| **1. JIL lineage** | JIL export, parser, condition parser, command classifier, AutoSys + ETLTool + DBX job nodes and edges, `env` on all tables | Every AutoSys job in dev and prod is classified; chains ETLTool → DBX → MSTR job are visible; unresolved list reviewed |
| **2. App mapping** | DBX job → tables, cube/event resolution, cube → app from existing lineage, `app_pipeline` table, cross-check | Any application can be traced to its AutoSys jobs, DBX job and ETLTool job |
| **3. Monitoring + health** | Run collection, status roll-up, SLA config, baselines, health checks; Daily Status, Impact and Health views | Daily status and health per app are correct for 2 weeks against manual checks |
| **4. Operations (dev)** | Action service, policy, preview, audit, AutoSys executor; Operations view | Rerun, hold/release and kill work in dev with full audit; prod is denied in tests and in practice |
| **5. History + insights** | Failure records, categorization, MTTR, JIL change log, env drift, flaky/slow jobs, SLA risk, cost | Failure History, Insights and Env Compare views reviewed with the team |
| **6. Correlation + alerts** | `batch_id` through AutoSys → POJO → Databricks → MSTR; alerts on Unhealthy / SLA risk | One batch can be traced exactly across all systems |

---

## 17. Open items to CONFIRM before coding

1. Exact command formats for ETLTool, POJO and MSTR jobs (for `command_patterns.yaml`).
2. Does the POJO take the Databricks job ID on the command line or from a config file? Can it return/log the run ID?
3. Does the MSTR Python script take cube IDs, event IDs, or both? One per job or a list?
4. AutoSys: which instances to export, who runs `autorep`, and the allowed source for run status.
5. Are any cubes refreshed only by Strategy schedules (not AutoSys)?
6. Is Unity Catalog lineage enabled for all workspaces that run these jobs, and does our service principal have `SELECT` on `system.access` and `system.lakeflow`?
7. What does ETLTool expose for phase 2 (config files, control tables, metadata repository)?
8. Business SLAs per application.
9. Final list of environments (dev and prod, or also a test/QA environment?).
10. How we can run `sendevent` in dev: AutoSys REST web services or a CLI host, and which service account.
11. Who gets which role (viewer / operator / admin), and is any action ever allowed in prod?
12. Can we read AutoSys `std_out_file` / `std_err_file` logs for error excerpts?
13. Cross-environment read access for Env Compare: read-only grant or Delta Sharing?
14. Do we have `SELECT` on `system.billing.usage` for the cost insight?

---

## 18. Validation checklist (run before calling any phase complete)

- [ ] Job count in `autosys_job` = job count in the JIL export.
- [ ] Every job has a `job_class`; `OTHER` jobs reviewed.
- [ ] 10 sample applications traced by hand (JIL + Workstation "Dependent Subscriptions") match `app_pipeline` exactly.
- [ ] Every event ID used in AutoSys resolves to at least one cube, or is in `unresolved_item`.
- [ ] Cross-check (§6.5) mismatches reviewed with the data engineering team.
- [ ] Every table row has an `env` value; no row mixes dev and prod data.
- [ ] With `actions_enabled: false`, every action type is denied (unit test + manual test in prod UI).
- [ ] Each action type tested in dev: audit row written before execution, result updated after, new run linked in `run_event`.
- [ ] Dry run executes nothing.
- [ ] Health checks match manual review for 10 sample pipelines.
- [ ] `UNKNOWN` failure category is under 10% of failures after rule tuning.
- [ ] No real names or credentials in the repo (`grep` before every commit).
