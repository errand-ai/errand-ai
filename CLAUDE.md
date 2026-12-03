# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **errand** project. It is in early development — the repository uses OpenSpec (spec-driven workflow) for structured change management.

## OpenSpec Workflow

This project uses the `openspec` CLI (v1.1.1) with the `spec-driven` schema. Changes follow an artifact-driven workflow:

1. **Create a change**: `openspec new change "<name>"` — scaffolds `openspec/changes/<name>/`
2. **Create artifacts in order**: proposal → design + specs (parallel, both depend on proposal) → tasks
3. **Implement**: Work through tasks, marking `- [ ]` → `- [x]` as each is completed
4. **Archive**: Once the implementation tasks are done, archive the change **on the feature branch and commit it as part of the same PR** — never as a follow-up PR

**Archive belongs in the PR that implements the change.** Run `openspec archive <name>` before merging and commit the result (the flattened `openspec/specs/` update plus the move into `openspec/changes/archive/`) alongside the code it describes. A change and the spec it establishes should land in one commit range, so a reader of `git log` sees the requirement and its implementation together, and `main` never carries an active change whose work is already merged.

Consequences to plan for, not reasons to defer:
- Archiving re-triggers CI and produces a new image tag, so any pre-archive deployment verification must be repeated on the post-archive build.
- Do **not** write tasks of the form "merge, then archive".
- Anything that can only happen at or after the merge (merging itself, confirming Renovate auto-closed superseded PRs, re-verifying the redeploy, branching the next change) must be written as a **plain bullet under a "Post-merge notes" heading, not a checkbox**. The task list is frozen when the archive is committed, so such a checkbox can never be ticked and leaves the archived change looking permanently incomplete. A `tasks.md` reaching archive should have no unchecked boxes.
- `openspec archive` refuses to drop a scenario present in the current spec — it compares scenario **headings**, and silently losing one is the failure it exists to prevent. Renaming a scenario is not an expressible delta operation, so when the heading itself is wrong: keep the old heading in the `MODIFIED` block so the archive succeeds, then rename it in the flattened `openspec/specs/` file **in the same PR**. Correcting only the body leaves a scenario whose heading contradicts it.
- Never hand-copy a delta into `openspec/specs/` — CI rejects `ADDED/MODIFIED/REMOVED/RENAMED Requirements` headings there. Let `openspec archive` flatten it.

When updating a design decision across artifacts, grep the change directory for the old term to ensure all references are updated (proposal, design, specs, and tasks must stay in sync).

### Key Commands

```bash
openspec new change "<name>"              # Start a new change
openspec status --change "<name>"         # Check artifact status
openspec status --change "<name>" --json  # Machine-readable status
openspec instructions <artifact> --change "<name>"        # Get artifact template/instructions
openspec instructions apply --change "<name>" --json      # Get implementation instructions
openspec list --json                      # List all active changes
openspec schemas --json                   # List available workflow schemas
```

### Slash Commands (Claude Code Skills)

- `/opsx:new` — Start a new change
- `/opsx:continue` — Create the next artifact for a change
- `/opsx:ff` — Fast-forward: create all artifacts in one go
- `/opsx:apply` — Implement tasks from a change
- `/opsx:verify` — Verify implementation matches change artifacts
- `/opsx:archive` — Archive a completed change
- `/opsx:explore` — Think through ideas before starting a change
- `/opsx:sync` — Sync delta specs to main specs

## Project Structure

```
Dockerfile             # Multi-stage: node (frontend build) + python (errand)
Dockerfile.hindsight   # errand-hindsight: upstream slim + transformers/flashrank + baked models
deploy/
  docker-compose.yml   # Reference deployment (published images)
  init-databases.sh    # Postgres first-run: litellm database + the vector and pg_trgm extensions
  hindsight-image-selftest.py  # Build-time assertion for Dockerfile.hindsight
testing/
  docker-compose.yml   # Local dev environment (Docker Compose)
  init-db.sh           # Postgres first-run: the vector and pg_trgm extensions
openspec/
  config.yaml          # OpenSpec config (schema: spec-driven)
  changes/             # Active changes (created by openspec new)
errand/
  main.py              # FastAPI app (API endpoints + static file serving)
  clarify.py           # Intake clarification service (task spec drafts)
  task_creation.py     # Shared Task-building helper (POST /api/tasks + draft confirm)
  task_manager.py      # Async TaskManager (runs as background task in server process)
  mcp_server.py        # MCP Streamable HTTP server (tools: new_task, task_status, etc.)
  auth.py              # OIDC config, JWT validation, role extraction
  auth_routes.py       # /auth/login, /auth/callback, /auth/logout
  models.py            # SQLAlchemy models (Task, Tag, Setting)
  database.py          # DB engine/session setup
  llm.py               # OpenAI SDK client, LLM title generation
  container_runtime.py # Pluggable container runtime (Docker, K8s, Apple) with async interface
  alembic/             # Database migrations
evals/
  cli.py               # LLM eval driver (run/retro) — pure MCP client
  corpus/              # Per-workload frozen task specs (YAML)
  tests/               # Eval driver unit tests (fake MCP client + judge)
frontend/
  src/                 # Vue 3 app source
  src/stores/auth.ts   # Pinia auth store (token, idToken, roles)
helm/
  errand/              # Helm chart for K8s deployment
.github/
  workflows/build.yml  # CI: build images + Helm chart, push to GHCR
```

## Tech Stack

- **Frontend**: Vue 3 + Vite + Tailwind CSS (with Pinia for state management)
- **Backend**: Python FastAPI + SQLAlchemy + Alembic
- **Task Processing**: Async TaskManager runs as a background task inside the server process (no separate worker)
- **Database**: PostgreSQL (external, app manages migrations via Alembic)
- **Deployment**: Helm chart on Kubernetes, ArgoCD
- **CI/CD**: GitHub Actions, immutable versioning from `VERSION` file
- **Auth**: Keycloak OIDC (Authorization Code flow, confidential client)

## Development Workflow

Changes are implemented sequentially — one change at a time, branching from `main`. Do not start implementing a new change until the current one is merged.
**Never push directly to main** — always use a feature branch + PR. After a PR is created, use new commits (not amend + force-push).

### 1. Create a feature branch

```bash
git checkout -b <feature-name>
```

Use descriptive branch names (e.g. `add-task-queue`, `fix-auth-redirect`, `update-helm-probes`).

### 2. Bump the VERSION file (semantic versioning)

Before any code changes, increment the version in `VERSION` following [semver](https://semver.org/):

- **MAJOR** (X.0.0) — breaking API or data model changes
- **MINOR** (0.X.0) — new features, backwards-compatible additions
- **PATCH** (0.0.X) — bug fixes, minor corrections, config tweaks

CI enforces immutable tags — if you forget to bump, the pipeline will fail on duplicate tags.

### 3. Develop and test locally

Run the full stack locally with Docker Compose and verify changes **before committing**:

```bash
docker compose -f testing/docker-compose.yml up --build  # Build and start all services (postgres, migrations, errand)
docker compose -f testing/docker-compose.yml down        # Stop and remove containers
```

Local URL: `http://localhost:8000` (errand serves both API and frontend static files).

**Every commit must pass local testing.** Do not commit code that hasn't been verified with `docker compose up --build`. The CI pipeline builds images and ArgoCD deploys them — broken commits on a branch waste CI resources and risk bad deployments.

### 4. Push and create a pull request

```bash
git push -u origin <feature-name>
gh pr create --title "<short description>" --body "<details>"
```

**Draft PRs run no CI.** `build.yml` and `openspec-validate.yml` skip every job on a draft (an `if:` on the jobs that nothing else needs; the rest skip through `needs`), and `claude-code-review.yml` already did. Marking a PR "Ready for review" fires `ready_for_review` and starts all three, so a draft gets no image and cannot be deployed to test. Renovate opens its PRs as drafts (`draftPR: true` in the shared `errand-ai/.github` preset); mark one ready to build it.

### 5. Verify the PR deployment before merging

After pushing, CI builds container images and the Helm chart. **Before merging the PR**:

- Confirm the GitHub Actions build completes successfully (images + Helm chart pushed to GHCR)
- Verify the built images and Helm chart deploy cleanly on Kubernetes (ArgoCD sync or manual `helm upgrade --dry-run`)
- Check the running deployment is functional (pod health, ingress routing, basic smoke test)

**Do not merge a PR until the built artifacts have been validated on Kubernetes.** A green CI build alone is not sufficient — the deployment must work end-to-end.

### 6. Archive the change before merging

```bash
openspec archive "<change-name>" -y   # flattens delta specs, moves change to archive/
git add openspec/ && git commit        # part of THIS PR, not a follow-up
```

See the OpenSpec Workflow section above. Re-verify the redeployed build afterwards, since this produces a new image tag.

### 7. Clean up after merge

```bash
git checkout main
git pull origin main
git branch -d <feature-name>  # delete local branch (remote is deleted by GitHub on merge)
```

## Serena (Code Intelligence)

This project uses a Serena MCP server for semantic code navigation. Config: `.serena/project.yml`

- Languages: Python (pylsp) + Vue — Python listed first so `.py` files use pylsp, not Vue LSP
- `pylsp` is installed into Serena's uv-managed Python, not the system Python
- After changing `.serena/project.yml`, restart Serena via `/mcp` in Claude Code, then `activate_project`
- Verify Python LSP: `get_symbols_overview` on a `.py` file should return Python symbols, not `{"Module": ["script setup"]}`

## Memory (Hindsight) — for Claude Code itself

This section is about *your* memory as a coding agent, not about the Hindsight errand ships to its own users. For the latter see **Agent Memory Runtime (errand-hindsight)** below; the two are unrelated deployments that happen to run the same software.

This project uses a [Hindsight](https://hindsight.vectorize.io) MCP server for persistent memory across conversations. The server is configured as `hindsight` in Claude Code's MCP settings, connected to the `claude-code` memory bank at `https://hindsight.coward.cloud/mcp/claude-code/`.

**You must use Hindsight for all memory operations in this project — do not use local auto-memory files.**

### When to store memories (retain)

- After completing a significant change or implementation
- When discovering important architectural decisions, patterns, or conventions
- When learning project-specific gotchas, workarounds, or debugging insights
- When the user explicitly asks you to remember something

### When to recall memories

- **At the start of every conversation**: recall relevant context about the project, recent changes, and conventions
- Before starting any non-trivial task: recall related past work, decisions, and patterns
- When the user references something from a previous session

### Tools

- **`mcp__hindsight__retain`** — Store a memory. Provide a clear, factual `content` string. Use `context` to categorize (e.g. `"architecture"`, `"conventions"`, `"decisions"`, `"debugging"`).
- **`mcp__hindsight__recall`** — Search memories. Provide a natural language `query`. Use `max_results` to control how many results to retrieve.

### Debugging

- Hindsight REST API is available at `https://hindsight.coward.cloud/api/` (e.g. `/api/banks` lists memory banks)

## Authentication (Keycloak SSO)

- OIDC Authorization Code flow: backend is the confidential client, handles code exchange
- JWT audience validation disabled — Keycloak sets `aud: "account"`, not the client_id
- Roles claim: `resource_access.errand.roles` (client-specific, not `realm_access.roles`)
- Logout requires `id_token_hint` parameter to Keycloak end-session endpoint
- Token + id_token delivered to frontend via URL fragment from `/auth/callback`

## Task Processing (TaskManager)

The `TaskManager` (`errand/task_manager.py`) runs as an asyncio background task inside the FastAPI server process. It replaces the previous standalone worker process.

- **Leader election**: Postgres advisory lock (`pg_try_advisory_lock`) ensures only one replica processes tasks
- **Concurrency control**: `asyncio.Semaphore` limits concurrent tasks (configurable via `max_concurrent_tasks` setting, default: 3)
- **`TASK_MANAGER_ENABLED` env var**: Set to `false` to disable task processing (default: `true`)
- **`CONTAINER_RUNTIME` env var**: `docker` (default) or `kubernetes` — selects the runtime
- **DockerRuntime**: Wraps Docker SDK, used for local dev via docker-compose (host Docker socket)
  - `TASK_RUNNER_NETWORK` env var: when set, uses named Docker network instead of `network_mode="host"`
- **KubernetesRuntime**: Creates K8s Jobs + ConfigMaps, used in production
  - Jobs labelled with `app.kubernetes.io/managed-by: content-manager-worker`
  - Input files injected via ConfigMap mounted at `/workspace`
  - Output read from `/output/result.json` (emptyDir volume)
  - Orphaned Jobs cleaned up on startup
  - Server needs a ServiceAccount with RBAC for jobs, configmaps, pods, pods/log, pods/exec
- **Container runtime async interface**: Both sync and async methods on `ContainerRuntime` base class; KubernetesRuntime has native async overrides
- **Playwright**: Configured via `PLAYWRIGHT_MCP_URL` env var (standalone service, no sidecar management)
- **Google Workspace CLI (`gws`)**: Bundled in the task-runner image at `/usr/local/bin/gws`. When a user has connected Google Workspace, the access token is injected as `GOOGLE_WORKSPACE_CLI_TOKEN` and the matching agent skills are merged into `/workspace/skills/` from `/app/system-skills/gws/` on the server. Replaces the previous `gdrive-mcp` sidecar (removed; `GDRIVE_MCP_URL` is no longer used). Pinned via `GWS_VERSION` build arg.
- **Mid-task Google token refresh**: Google access tokens have a 60-minute TTL; long-running tasks can exhaust the token mid-flight. The `execute_command` wrapper in `task-runner/main.py` detects `"status": "UNAUTHENTICATED"` in subprocess output, calls `POST ${ERRAND_API_URL}/api/google/refresh-token` (force-refresh, bypasses the 5-minute buffer), mutates `os.environ["GOOGLE_WORKSPACE_CLI_TOKEN"]`, and re-runs the same command once — transparently from the LLM's perspective. Two env vars are injected alongside `GOOGLE_WORKSPACE_CLI_TOKEN`: `ERRAND_API_URL` (the errand server base URL, derived from `ERRAND_MCP_URL`) and `ERRAND_API_KEY` (a *per-task* opaque bearer — NOT `mcp_api_key`, which would be readable by every task via `/workspace/mcp.json`; the bearer is stored in Valkey under `google_refresh_token:<bearer>` → `<task_id>` with an 8-hour TTL and validated by `errand/google_routes.py`). A module-level `asyncio.Lock` deduplicates concurrent refreshes; recovery is capped at one retry per `execute_command` invocation; a `token_refreshed` event is emitted to the transcript on every refresh attempt. OneDrive mid-task refresh is not yet implemented (its token lives in the MCP `Authorization` header and requires a different mechanism).
- **System skills**: `/app/system-skills/<set>/` contains skill sets baked into the server image at build time. The task manager loads them on demand via `SYSTEM_SKILL_REGISTRY` in `task_manager.py` — each entry maps a runtime condition (over a task-context dict) to a skill set path. Currently registered: `gws` (Google token), `cloud-storage` (OneDrive injected), `hindsight` (Hindsight URL configured), `repo-context` (always), `binary-files` (always). Cloud storage, Hindsight, repo-context, and binary-file handling instructions are delivered as `SKILL.md` files in these sets — the system prompt no longer carries inline blocks for them. Registry entries with `exempt_from_profile_filter=True` (everything except `gws`) survive the per-profile external-skill filter, preserving the always-present semantics those instructions had as inline prompt blocks. Adding a new system skill set = drop the SKILL.md files under `system-skills/<set>/<skill>/` (the build context for both Dockerfiles is the repo root) and add an entry to `SYSTEM_SKILL_REGISTRY`. Skills merge into the archive at the lowest precedence (DB > git > system).
- **Local dev**: docker-compose uses `CONTAINER_RUNTIME=docker` (default)
- **Context telemetry**: `on_llm_end` emits `llm_turn_end` per turn carrying the provider's own `input_tokens`/`output_tokens`/`cached_tokens` plus `duration_ms`, paired to `llm_turn_start` by `turn_id`. `ModelSettings(include_usage=True)` is required for this — the agent SDK only requests the streaming usage chunk when the client points at `api.openai.com`, and errand's points at LiteLLM, so without it every turn reports zero. A usage block of all zeros is treated as no measurement rather than a measurement of zero. Crossing 75% or 90% of the ceiling emits one `context_pressure` (per crossing, not per turn; a threshold dropped back below can be crossed again). `context_snapshot` carries the largest context contributors by role, tool name and size — never content — on compaction trigger, compaction failure, or a threshold crossing. The server excludes `context_snapshot` from the live path (`LIVE_EXCLUDED_EVENT_TYPES` in `task_manager.py`): `_live_log_message` returns `None`, so it reaches neither the Valkey publish nor the replay buffer, and stays only in the container log for Loki.
- **Turn usage badge**: `@errand-ai/ui-components` ≥0.18.0 consumes `llm_turn_end` into its turn group by `turn_id` and renders `Turn · <model> · 5.5k tokens · 3.3s` on the separator; it consumes `context_pressure` silently. Below 0.18.0 both types fall through `FlatEntryView`'s final `v-else` (which renders `entry.data.line`, undefined for them) and draw an empty element per turn — so the pin is a correctness constraint, not just a feature gate. `frontend/src/components/__tests__/TaskLogViewerTurnUsage.test.ts` mounts the real published component against a captured event stream to guard that seam; neither repo's own suite covers it.
- **Context ceiling**: `max_context_tokens` setting (default 150000) resolves via `_read_settings` and is forwarded to the runner as `MAX_CONTEXT_TOKENS`. It is the compaction trigger *and* the denominator for the pressure thresholds. Adding a runner env var takes two edits — the `Setting.key.in_([...])` select list in `_read_settings` and the `env_vars[...]` assignment; doing only the second yields a setting that silently does nothing. No settings-UI card yet.
- **Known defect — the compaction estimator undercounts**: `_estimate_tokens` serialises only the message list, while the real prompt also carries the instructions and tool schemas. Measured on a real run: estimate 501 tokens against a provider-reported 5,925, a roughly fixed ~5,400-token blind spot. It shrinks proportionally as messages grow (~4% on a 145k history), so compaction fires late rather than never. Do not treat `_estimate_tokens` as comparable to `input_tokens`.
- **Reading a `context_snapshot`**: its `estimated_tokens` is measured on the SDK's *full, uncompacted* message list, so within one task it climbs monotonically and can run several times the ceiling — one production task reached 589,171 against a 150,000 limit across 39 compaction triggers. That is not compaction failing to reclaim: the SDK discards `call_model_input_filter` output and rebuilds history from the run loop's own items each turn (see the `_compaction_summary` comment in `task-runner/main.py`), so `_compact_context` is handed the whole history every turn and `estimated_tokens` is its *input*, never its result. The same task's measured prompt peaked at 126,149. Only `input_tokens` describes what reached the model, and only it is a statement about context pressure; the compaction sawtooth is visible in that series alone.
- **Agent defaults (`max_turns`, `reasoning_effort`)**: registry settings (defaults `200` / `medium`) resolved env → DB → default via `resolve_setting_value` in `_read_settings` — not the select list — and forwarded as `MAX_TURNS` / `REASONING_EFFORT` unless the profile overrides them. `GET /api/worker/defaults` uses the same resolver, so the profile modal's "Deployment default" is the value applied. The env vars still win and lock the field in the UI, which is why neither compose file nor the Helm default sets `MAX_TURNS` any more. A `null` PUT deletes the stored override. Edited on the Task Management tab (`TaskManagementCard`, ui-components ≥0.23.0) alongside `timezone` and `task_runner_log_level`; `PUT /api/settings` validates all four (`_SETTING_VALIDATORS` in `main.py`).
- **LLM request timeout**: The task manager resolves the per-task LLM timeout (`profile.llm_timeout` → `task_processing_timeout` setting → `30`s default) and passes it to the runner via the `LLM_REQUEST_TIMEOUT` env var. The runner constructs `AsyncOpenAI(..., timeout=...)` with the value. Compaction has a separate `COMPACTION_TIMEOUT_SECONDS` env var that does NOT inherit from `LLM_REQUEST_TIMEOUT`.

## Agent Memory Runtime (errand-hindsight)

The memory service errand ships to its users. Built from `Dockerfile.hindsight`, published as `ghcr.io/errand-ai/errand-hindsight` alongside the other four images.

**What it is.** `FROM ghcr.io/vectorize-io/hindsight-api:0.9.2-slim` plus exactly two named packages, `transformers` and `flashrank`, installed into the base image's venv at `/app/api/.venv` with `uv` (that venv has no `pip`). Nothing is patched or vendored. The base tag is pinned, never `latest-slim`, and Renovate tracks the `ARG HINDSIGHT_BASE_TAG` line via a custom manager in `renovate.json`.

**Why it exists.** Upstream's slim image already carries `onnxruntime`, `tokenizers`, `huggingface_hub` and the `OnnxEmbeddings` provider, but not `transformers` — so `OnnxEmbeddings.initialize()` raises `ImportError` and slim cannot embed locally at all. One pure-Python package away from working. Reported upstream as [vectorize-io/hindsight#4116](https://github.com/vectorize-io/hindsight/issues/4116); if it is accepted this image reduces to stock slim plus `flashrank` and the baked models.

**Measured sizes** (arm64, `docker images`). The proposal's "2.98 GB" was an underestimate; these are the built figures:

| image | size |
|---|---|
| upstream `0.9.2-slim` | 2.90 GB |
| **`errand-hindsight`** | **3.85 GB** |
| upstream full | 5.47 GB |

The gap is models, not code: `multilingual-e5-small`'s `onnx/model.onnx` is a 470 MB fp32 export (small in parameters, but multilingual, so the token-embedding matrix dominates), plus 37 MB of FlashRank. **RAM does not follow disk** — under identical load, full measured 892 MiB and slim+onnx 1.35 GiB. slim+onnx uses *more*, most likely ONNX Runtime's CPU memory arena. The win is disk and download size only.

**Models are baked in** at `/opt/hindsight-models/`, deliberately outside `$HOME`: deployments mount a volume over `/home/hindsight/.cache`, which would shadow anything baked underneath it. First run needs no network.

Two non-obvious build rules, both worth several hundred MB:
- Never `chown -R` the model directory after populating it — chown rewrites every file into a duplicate layer (+549 MB measured). Create the directory owned by uid 1000 while empty, then download as that user.
- Never fetch the model with `*.json` globs — the HF repo carries a second copy of the tokenizer inside `onnx/` (17 MB for `tokenizer.json` alone).

**The build self-tests.** `deploy/hindsight-image-selftest.py` runs as the last layer, offline, as the runtime user: it initialises both providers against the baked artefacts, asserts the graph reports 384 dimensions and actually embeds, and asserts `torch` and `sentence_transformers` are absent. A failure fails the build, so nothing is published. Verified by construction against three broken bases (transformers removed, venv relocated, wrong dimension).

**`flashrank` is not optional.** Dropping the neural reranker for `rrf` halved recall@1 (0.87 → 0.40) on the same bank with the same vectors. `rrf` is rank-fusion passthrough; it belongs only as the terminator of a fallback chain.

### Configuration in compose

- **One database, two schemas.** Hindsight shares errand's PostgreSQL database with `HINDSIGHT_API_DATABASE_SCHEMA=hindsight`. There is no `CREATE DATABASE hindsight` any more. Alembic owns `public` and never touches the other — enforced by `errand/tests/test_alembic_schema_boundary.py`, which scans migration *source* so it constrains future migrations too. **Both `vector` and `pg_trgm` are installed by the postgres init script, in `public`, and the `pg_trgm` line is load-bearing** — left to itself Hindsight creates that one in its own tenant schema, where its runtime cannot resolve the `%` operator, and every `retain` then fails in entity resolution and retries forever. Nothing surfaces it: the container is healthy, `/health` returns 200, and the MCP `retain` call still returns `accepted`, so the only symptom is that memory never appears. The init script wins because `CREATE EXTENSION IF NOT EXISTS` matches on the *database*, not the schema, making Hindsight's misplaced create a no-op — which is also why a wrong schema there would be worse than omitting the line. Upstream: [#4118](https://github.com/vectorize-io/hindsight/issues/4118). Do not remove or 'tidy' either line.
- **Authentication.** `HINDSIGHT_API_MCP_AUTH_TOKEN` **does not exist** — do not look for it. Auth is a tenant extension: `HINDSIGHT_API_TENANT_EXTENSION=hindsight_api.extensions.builtin.tenant:ApiKeyTenantExtension` plus `HINDSIGHT_API_TENANT_API_KEY`. It closes the **whole HTTP surface**, REST included, not just `/mcp`; `/health` stays open, so healthchecks are unaffected. Any future server-side REST call from errand (e.g. `memory-status-panel`) must carry the bearer.
- **errand mints the bearer.** `ensure_hindsight_token()` (in `settings_registry.py`, called from the lifespan) generates and persists `hindsight_token` when a Hindsight URL is configured and neither `HINDSIGHT_TOKEN` nor the setting supplies one. It never overwrites a configured value, and is idempotent across restarts. The key carries `mask_always: True` in `SETTINGS_REGISTRY`, so `GET /api/settings` masks it whatever its source — unlike `mcp_api_key`, which the settings UI exists to display.
- **`HINDSIGHT_API_WORKER_ID` is pinned to the service name.** The default is the container hostname, which changes on every recreate; upstream warns at start-up that this can strand claimed operations.
- **Volume ownership.** Docker creates a root-owned empty volume when the image has no directory at the mount point, and Hindsight runs as uid 1000 — hence the `hindsight-init` service. `errand/tests/test_compose_hindsight.py` asserts every mount into Hindsight is covered, in both compose files, because they previously drifted.

### The Control Plane is opt-in

Graph exploration, per-memory editing, directives and webhooks: an expert debugging tool, not part of the product. It used to be published on `9999` unconditionally in both compose files. It now sits behind the `memory-ui` profile and starts only on request:

```bash
docker compose -f testing/docker-compose.yml --profile memory-ui up   # local dev
docker compose --profile memory-ui up                                 # from deploy/
```

A default `docker compose up` starts no Control Plane and publishes no port for it. When started, it authenticates to the API with the same bearer (`HINDSIGHT_CP_DATAPLANE_API_KEY`) and has its own login (`HINDSIGHT_CP_ACCESS_KEY`, defaulted to the same value — unset would mean no login at all on a UI with full read/write access to every memory).

**Kubernetes is out of scope.** The Helm chart still points `hindsight.url` at an externally-installed instance.

## LLM Providers

`llm_providers` is a multi-row table with one default; the inference path is `AsyncOpenAI(base_url=provider.base_url, api_key=...)`. **`litellm` is one value of `provider_type`**, alongside `openai_compatible` and `unknown` — a proxy is an option, not the architecture. `source` distinguishes `database` (hand-configured), `env` (`LLM_PROVIDER_{N}_*`, read-only in the UI), and `detected` (found by scanning).

**The vantage-point rule: probe from the consumer's vantage point and store the URL that answered.** errand-server, the memory service and every task container all reach the container host by the same gateway name, so the URL that worked at probe time is the URL that works at use time. There are no placeholder tokens and no per-consumer rewriting — which is only true because the vantage points were made to agree.

- **`HOST_GATEWAY_ADDRESS`** (`errand/host_gateway.py`) — the address by which the server reaches the container host, defaulting to `host.docker.internal`. Injected, never inferred: Docker resolves the host by that name, Apple Containerization uses a vmnet gateway address (errand-desktop computes it), and a Kubernetes pod has no host at all. An explicitly empty value, or `CONTAINER_RUNTIME=kubernetes`, means local detection is unavailable — which is reported, not raised. Both compose files map the name with `extra_hosts: ["host.docker.internal:host-gateway"]` on the **errand** and **hindsight** services; `errand/tests/test_compose_host_gateway.py` guards that, because the two files have drifted before.
- **`DockerRuntime` adds the same host entry to task containers**, but *only on a named network*. Under `network_mode="host"` the container already shares the host namespace and the alias is meaningless — which is why a `source="detected"` provider is **refused** under host networking (`task_containers_use_host_networking()`), failing before the task starts with an error naming `TASK_RUNNER_NETWORK`. Carrying two URL forms was the alternative and is worse.
- **Local AI detection** (`errand/local_ai_detection.py`, `POST /api/llm/providers/scan-local`) probes a **fixed candidate table**, never a port range: ollama 11434, lm-studio 1234, llama.cpp 8080, jan 1337, vllm 8000, localai 8080, gpt4all 4891, mlx 10240. llama.cpp and LocalAI share 8080, so **what answered is identified from its `/v1/models` response** (`owned_by` markers), never from the port; an unrecognised response on a shared port is named `local-ai-<port>` rather than guessed at. Reconciliation mirrors `scan_env_providers`: upsert by name, delete stale `detected` rows, clear model settings that referenced them. A name already held by another `source` is **skipped, not taken over**. A scan claims the default only on a genuinely empty install. Detection stores `sk-no-key-required` as the API key — `api_key_encrypted` is NOT NULL and local runtimes ignore `Authorization`, but an empty string sends a bare `Bearer` header some servers reject.
- **Unavailable is not "nothing found".** When detection is unavailable the scan probes nothing *and reconciles nothing* — deleting healthy providers because we could not look would be worse than saying so.
- **Provider catalog** (`errand/provider_catalog.py`, `GET /api/llm/provider-catalog`) — 18 hosted providers plus a LiteLLM entry and **Other (OpenAI-compatible)**, both of which take a caller-supplied base URL. `POST /api/llm/providers` accepts an optional `catalog_id`; without one, `name` and `base_url` stay required, so the pre-existing contract is unchanged. Each entry carries `supports_model_listing` — Gemini's OpenAI-compat surface 404s on `/models` while `/chat/completions` answers, so it is marked rather than dropped. **Re-verify base URLs when editing**: 200/401/403 from an unauthenticated `GET {base_url}/models` proves the endpoint exists; 404 or DNS failure proves the entry wrong.
- **Reachability** — `GET /api/llm/providers/{id}/reachability` re-probes and reports, deliberately **without writing**. A transient outage must not silently rewrite a provider's stored type.
- **Model mode** — `ModelMetadataCache.mode` (migration `032`, nullable) carries the registry's `mode` per model. A provider's own reported mode wins; the registry fills the silence. Mode filtering now applies to **every** provider type, not just LiteLLM. Models whose mode neither source knows are **returned with `mode: null` rather than dropped** — this changed the previous behaviour, where a non-chat filter was strict; strictness would show an empty dropdown to anyone whose provider publishes no modes, which is every local runtime. A name heuristic is not a substitute: a substring check for `embed` misses `bge-m3`.

## LLM Timeouts

There are three independent timeout settings, each scoped to one call site, plus a per-profile override:

| Setting key | Used by | Default |
|---|---|---|
| `title_generation_timeout` | `errand/llm.py:generate_title()` | 30s |
| `task_processing_timeout` | task-runner agent loop (via `LLM_REQUEST_TIMEOUT` env) | 30s |
| `transcription_timeout` | `errand/llm.py:transcribe_audio()` | 30s |

Per-profile override: `task_profiles.llm_timeout` (nullable integer). When non-null on the profile attached to a task, it supersedes `task_processing_timeout` for that task only.

The built-in default behind `task_processing_timeout` is 30s, except for a provider with `source="detected"`, which gets `DETECTED_PROVIDER_LLM_TIMEOUT` (300s) — a local runtime's first request loads model weights from disk before producing a token, measured at ~7s for a 13GB model on fast storage and proportionally longer on slower disks. This raises a *default* only: an explicit profile or setting value still wins. The renamed `title_generation_timeout` was previously called `llm_timeout`; migration `026` renames the row in place.

## Kubernetes Deployment

- **ArgoCD version**: v3.3.0 (image tag `latest`) — RBAC model follows v3 conventions
- **ArgoCD app name**: `errand` (not `errand-rancher` — the `-rancher` suffix is only on the values file)
- **ArgoCD gotcha**: Non-existent app names return `PermissionDenied` (not `NotFound`) — always verify the app name with `list_applications` before debugging RBAC
- **ArgoCD RBAC testing**: `kubectl -n argocd exec deploy/argocd-server -- argocd admin settings rbac can <user> <action> <resource> '<project>/<app>' --namespace argocd`
- **ArgoCD MCP account**: `mcpserver` local account (apiKey auth), role `readonly-user` (get, sync, restart deployments)
- **Cluster context**: `devops-consultants` / namespace: `errand`
- **Ingress**: nginx ingress controller (class `nginx`) — routes all paths to server (single service)
- **TLS**: cert-manager with `letsencrypt-prod-dns` ClusterIssuer (DNS-01 challenge; `letsencrypt-prod` uses HTTP-01 with haproxy class which doesn't work)
- **Database**: CloudNativePG — secret `errand-postgres-app`, key `uri`
- **Proxy headers**: uvicorn runs with `--proxy-headers --forwarded-allow-ips *` so `request.base_url` returns `https://` behind TLS-terminating ingress
- **ArgoCD values**: Override values at `~/github/argocd/errand-rancher-values.yaml`
- **KEDA**: Disabled for now (CRDs not installed on cluster)

## Helm Chart

- Image tags in templates default to `.Chart.AppVersion` when `values.image.tag` is empty
- CI sets `appVersion` via `helm package --app-version` from the VERSION file
- PR builds get tags like `0.4.0-pr2.<run_number>` (the `github.run_number` suffix makes every push to the PR branch a unique, increasing SemVer pre-release so ArgoCD redeploys each commit — no need to bump `VERSION` per PR commit); main builds get `0.4.0`
- Server serves frontend static files in production (Vite build output in `static/` directory)
- No separate frontend container — single combined Docker image

## MCP Server (Backend)

- MCP SDK `TransportSecuritySettings`: DNS rebinding protection is auto-enabled when FastMCP host defaults to `localhost` — rejects non-localhost Host headers with 421. Disabled via `enable_dns_rebinding_protection=False` since we use API key auth.
- MCP SDK dependency cascade: upgrading `mcp` can require bumping `pydantic`, `PyJWT`, and `uvicorn` minimum versions — check for conflicts when updating.
- Helm deploys Twitter secrets via `envFrom`/`secretRef` — K8s secret keys must match env var names exactly (e.g. `TWITTER_API_KEY`).

## Task Intake (clarification drafts)

Interactive task creation — the web "Add Task" box (`TaskSpecIntake.vue`), Slack `/task new` and `@`-mentions — goes through a `TaskSpecDraft` (`errand/clarify.py`, `/api/task-specs`) before any task exists. `POST /api/tasks` is unchanged and still classifies in one shot (API/MCP clients, "Needs Info" routing).

- `generate_title(..., want_questions=True, history=...)` lets the classifier ask up to 3 outcome-changing questions; without those arguments the prompt is byte-for-byte the old one. `clarification_max_rounds` (default 2) caps answer rounds — at the cap the draft is forced `ready` with `questions_unresolved`.
- **`TaskCreate` is `{input}` only**, so a confirmed draft cannot be re-posted to `POST /api/tasks` (it would re-classify). Both paths share `task_creation.create_task_from_fields`; `TaskResponse` and `sync_tags` live there too (re-imported by `main.py`) so `clarify` need not import `main`.
- Drafts are owned by the `created_by` identity (email, else `sub`; Slack: resolved email, else `slack:<id>`), so a Slack draft is the same user's draft on the web. Another owner's draft is a 404; a confirmed/abandoned one is a 409. Confirm claims the draft with a conditional UPDATE, so a double-click cannot create two tasks.
- **Slack answers arrive through `POST /slack/interactions`** (input blocks + Submit / Just run it / Cancel, `platforms/slack/intake.py`), because the app subscribes only to `app_mention` — plain thread replies never reach errand. Interactivity is therefore required for Slack task creation. Draft actions run as background tasks and reply via `response_url`: a classifier call can outlast Slack's 3s acknowledgement.
- Models (e.g. gpt-oss) return the string `"null"` for unset fields; `clarify._spec_value` normalises it. The one-shot `POST /api/tasks` path does not, and can store `repeat_interval = 'null'`.
- Expired drafts are abandoned and later deleted by `run_draft_sweeper` (lifespan, hourly).

## Slack outbound messaging

The task-runner can post to Slack via two MCP tools on `errand/mcp_server.py`:

- `slack_message(target, text, blocks?)` — post to a channel or DM a user. `target` accepts a channel ID, `#channel`, user ID, `@user`, or email. Returns `{ok, channel, ts, error?}`.
- `slack_reply(channel, thread_ts, text, blocks?)` — reply in an existing thread. Use the `ts` returned from a previous `slack_message` (or `slack_reply`) to chain follow-ons.

The bot token is loaded server-side from encrypted credentials and is never sent to the task-runner. Posts go through `errand/platforms/slack/outbound.py` which handles auto-join for public channels (`C…` IDs only — private/DM are not auto-joined), translates HTTP 429 into a structured error, and surfaces Slack errors verbatim.

**Allowlist setting**: `slack_outbound_allowlist` (key in `settings` table, value is a JSON list). Empty / unset = unrestricted within the workspace; non-empty = strict allowlist of channel/user identifiers in any accepted form. Allowlist entries are resolved to Slack IDs and compared against the resolved target.

**Bot scopes** (audit before re-installing the Slack app): `chat:write`, `chat:write.public`, `im:write`, `users:read`, `users:read.email`, `channels:read`, `groups:read`, `channels:join`.

Both tools are catalog-only (not in `DEFAULT_HOT_TOOLS`); the task-runner discovers them via `discover_tools`.

## LLM Eval Framework

A standing suite for measuring which model best serves each workload (especially which *local* model). It runs eval tasks through the **real** task pipeline and scores them with an LLM judge. See `openspec/specs/eval-*`, `evals/README.md`, and the operator handbook `docs/llm-eval-framework.md` (prereqs, config, running, interpreting results).

- **`evals/`** — a standalone driver CLI (`python -m evals.cli run|retro`), a **pure MCP client** (no DB/K8s/SSH). Corpus tasks live in `evals/corpus/<workload>/<nnn>-<slug>.yaml` (read-only workloads only for now). Scoring: programmatic assertions (`output_contains`/`output_regex`/`tool_called`) run first (any fail ⇒ `fail`), then the `claude` CLI judges against the rubric using a bounded transcript digest. Infra failures (skill install / MCP connect / zombie recovery / no `agent_start`) are classified from the transcript and excluded from model scores. Has its own `requirements.txt` + tests (`evals/tests/`, fake MCP client + fake judge — no live infra needed).
- **`is_eval` semantics** — `tasks.is_eval` (migration 030) is set **server-side at creation** for any task whose resolved profile name starts with `eval--` (see `errand/eval_marking.py`; wired into every creation path). `GET /api/tasks` and `/api/tasks/archived` exclude eval tasks unless `include_evals=true`, so the board never shows them (no frontend change). The flag is persisted (survives profile deletion) and included in `TaskResponse` / `_task_to_dict` event payloads.
- **New MCP tools** (`errand/mcp_server.py`) — `clone_task_profile` / `delete_task_profile` (restricted to the `eval--` name prefix, idempotent), `search_tasks` (full history incl. archived/deleted, AND filters, `is_eval` default-exclusion, limit cap 200), and `start_eval_run` / `record_eval_result` / `finish_eval_run` / `get_eval_run` (validation, server-stamped `errand_version`, unique `(run_id, workload, model, rep)` cell, finished-run guard). Results live in the `eval_runs` / `eval_results` tables.
- **Catalog exclusion** — all seven eval/admin tools are in `EXCLUDED_CATALOG_TOOLS` (`task-runner/tool_registry.py`): omitted from the tool catalog, refused by `discover_tools`, and skipped by the auto-enable-on-error recovery — a task LLM can never see or invoke them. (They're reachable with the shared `mcp_api_key`; the `eval--` name restriction bounds the blast radius. A separate admin key is the multi-user upgrade path.)

## Frontend Layout

- App.vue `<main>` has no max-width — content fills viewport width
- Header inner div has no max-width — logo left-aligned, user controls right-aligned
- KanbanBoard wraps TaskForm in `max-w-7xl mx-auto` to keep it constrained
- Kanban columns use `flex-1` to expand to fill available width
- Local dev: errand serves everything on port 8000 (frontend static files included in Docker build)

## Python Environment

The macOS system Python is 3.9.6 (`/usr/bin/python3`) — too old for this project (requires 3.12+). Always use the errand venv:

```bash
# Errand tests (from repo root)
DATABASE_URL="sqlite+aiosqlite:///:memory:" errand/.venv/bin/python -m pytest errand/tests/ -v

# Running any Python script
errand/.venv/bin/python <script.py>
```

Never use bare `python3` or `python` — they resolve to the system 3.9 which lacks required language features (e.g. `X | Y` union types, `match` statements). The errand venv at `errand/.venv/` has Python 3.12 with all project dependencies installed.

Homebrew provides newer Python versions at `/opt/homebrew/bin/python3.{12,13,14}`. To recreate the venv with a specific version:

```bash
/opt/homebrew/bin/python3.12 -m venv errand/.venv
errand/.venv/bin/pip install -r errand/requirements.txt
```

## Current State

- Version: tracked in the `VERSION` file (single source of truth — do not hard-code it here) — bump per semver for main/release commits (CI enforces immutable tags on `main`; PR builds auto-version via the `github.run_number` suffix, so no per-commit bump is needed on a PR branch)
- Sequential development: one change at a time, branch from main, PR to merge (see Development Workflow)
- Deployed at: https://errand.devops-consultants.net
- Tests: 2514 errand + 165 task-runner + 38 evals (pytest) + 348 frontend (vitest) — CI `test` job gates all five build jobs. Run each Python suite from its own directory (`cd task-runner && pytest tests`); collected from the repo root, `task-runner/tests` comes up short.
- 184 component specs in `openspec/specs/`
