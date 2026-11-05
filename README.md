# guppi-platform v3.33.2

**Guppi** — an AI Lifecycle Platform on Snowflake. One ARTIFACTS table is the source of truth; every initiative, research synthesis, app, model, narrative, defect, incident, audit, and widget lives in the wheel. A second database — the **RSI engine** (Level 9 · Recursion) — improves what the wheel builds, on a gated, domain-agnostic loop. Levels 2–9 of the CoCo Maturity Model.

> **New here? Read [`COCO.md`](COCO.md) first.** It is the contract: what is invariant (don't alter the guarantee), what is a default (yours to change), what is suggestive (author to taste), and the conformance gate that defines "you got Guppi."

Brand hierarchy: **Guppi** (product) → **GuppiWheel** (engine / `GUPPIWHEEL` db) → **Rocky / Cowork / TARS / Stewart** (agents) → **CoCo** (interface).

Includes:
- **Rocky** — autonomous research Cortex Agent (server-side, serverless 5-min Task). Opt-in *swarm* on hard research (`metadata.swarm` or `priority=high`): profiled, isolated roles reconciled by a different model, preserving conflicts — the ArcticSwarm isolate-then-reconcile pattern (RULE-030)
- **Radar** — standing weekday scan of major AI blogs. Isolated per-source fetch (ArcticSwarm fan-out) → portfolio-grounded assessment (relevance + related initiatives + *proposed* actions) → one rolling narrative
- **Cowork** — user-facing dispatch agent (submit, advance, query, publish)
- **Stewart** — propose-only grounding sub-agent (read-only audit; files fix proposals, never applies them) — RULE-027 / STO-36-O
- **Bob** — Guppi's delivery agent: grounds (web search), authors narratives via a cross-judge bake-off where no model judges its own work (RULE-023) with advisory *error-localization* on the winner (ArcticSwarm "Agent GPA"), writes epics/user-stories, builds a target's eval substrate, and drives the RSI target lifecycle (human-gated). Runs via the app / `DATA_AGENT_RUN` — **not** the Cowork UI (its coding sandbox isn't supported there).
- **TARS** — independent trust auditor (writes AUDIT artifacts)
- **The Bond** — the episodic-memory organ of the AILC: an append-only, co-created log of moments (`THE_BOND` database). Empty on install, private by default.
- **RSI engine** — the Level 9 (Recursion) capability: a gated, domain/metric-agnostic loop (`RSI_LOOP` / `RSI_ONBOARD`) that improves the artifacts the wheel builds. Separate `GUPPI_RSI_ENGINE` database; **delegation-grade today, net-positive gated on held-out proof**. See the `rsi` skill.
- **GUPPI viewer** — Flask app rendering Command Center, Flywheel, Outcomes and **Search** from `localhost:8888` (loopback only). Search (the default tab) is one box over open Chrome tabs, Chrome history/bookmarks, `~/Downloads`, your CoCo folders and Wheel artifacts, sorted by last viewed/updated, backed by a local SQLite FTS5 index (`~/.snowflake/cortex/guppi_local_index.db`, never in git).

## Lifecycle

```
Initiate → Research → Building → Built → Published
```

A Published artifact that spawns a follow-on creates a NEW artifact at Initiate. There is no "archived."

## The Bond

The Bond (`THE_BOND` database) is GuppiWheel's **episodic memory** — the third tier alongside the current-truth RULES engine and the procedural skills layer. It is an append-only log of co-created moments (decisions, corrections, synthesis) that preserves the *why* forever. See the `the-bond` skill for the operating model.

- **Empty on install.** `06_bond.sql` ships the substrate only — no moments. Your instance accretes its own lived experience (Bobiverse: same engine, different mind).
- **Private by default.** `VISIBILITY` defaults to `private` and a row access policy (`BOND_ACCESS_POLICY`) gates every row to admins, the owner, or rows explicitly marked `shared`. You do not share your Bond with just anyone — sharing is manual and deliberate, and there is **no automated share view by design** (the corpus is the moat and holds confidential moments).
- **Append-only.** Moments are immutable; when understanding evolves you add a new linked entry rather than overwrite. `SUPERSEDED_BY` is reserved for genuine errors, not for "the world changed."

## Install (fresh account)

**Prerequisites:**
- Install as a role with account privileges (ACCOUNTADMIN, or a role with `CREATE DATABASE`, `CREATE ROLE`, and `EXECUTE MANAGED TASK` for the serverless Rocky task).
- A warehouse must be **active in your session** — we do not dictate one. `05_agents.sql` binds agents to your `CURRENT_WAREHOUSE()` and fails loud if none is set:
  ```sql
  USE WAREHOUSE <your_wh>;
  ```

```bash
# 1. Clone or pull this plugin
git clone <this-repo> guppi-platform
cd guppi-platform

# 2. Run engine seeds in order — safe to re-run
snow sql -f seeds/engine/01_schema.sql
snow sql -f seeds/engine/02_rules.sql
snow sql -f seeds/engine/03_procs.sql
snow sql -f seeds/engine/04_semantic_view.sql
snow sql -f seeds/engine/05_agents.sql      # requires an active warehouse (see prereqs)
snow sql -f seeds/engine/06_bond.sql        # The Bond (episodic memory); ships EMPTY, private by default; requires an active warehouse

# 2b. RSI engine (Level 9 · Recursion) — separate GUPPI_RSI_ENGINE db. Optional-but-additive.
#     Run from the repo root (05_workflows PUT paths are repo-root-relative).
snow sql -f seeds/rsi/01_schema.sql
snow sql -f seeds/rsi/02_prereqs.sql        # ACCOUNTADMIN: compute pool + SNOWFLAKE.CORTEX_USER — required
snow sql -f seeds/rsi/03_procs.sql
# snow sql -f seeds/rsi/04_commit_loop.sql  # OPTIONAL git PR loop — edit the org + set the real token out-of-band first
snow sql -f seeds/rsi/05_workflows.sql

# 3. Bootstrap content — ONE TIME only on fresh accounts (seeds the ID registry; no artifacts)
snow sql -f seeds/content/bootstrap.sql

# 3b. Widget library (GUPPI_LIB) — grant-once/ACCOUNTADMIN; ships the canonical widget impls
snow sql -f seeds/library/01_widget_library.sql
# PUT the 7 build-template file-widgets to the stage (role must hold GUPPI_LIB_STEWARD)
for f in assets/widgets/*.sql; do snow stage copy "$f" @GUPPI_LIB.LIB.WIDGET_FILES/ --overwrite; done
# Mint the W-1..W-10 WIDGET catalog artifacts pointing at the impls (idempotent)
snow sql -f seeds/content/widget_catalog.sql

# 4. Verify: the conformance gate must report PASS on every row
snow sql -q "SELECT * FROM GUPPIWHEEL.PUBLIC.GUPPI_CONFORMANCE_V ORDER BY check_name;"

# 5. Install viewer dependencies and launch
pip install -r skills/guppi/requirements.txt
SNOWFLAKE_CONNECTION_NAME=YourConnection python3 skills/guppi/render_guppi.py --serve
# Open http://localhost:8888  (binds 127.0.0.1 only)
#   Search tab (press "/"): first use builds the local index (~15s). After that it refreshes once a day:
#   schedule `python3 skills/guppi/local_search.py --sync` (cron, launchd, or a CoCo Desktop automation, ~5s).
#   The Re-index button and Close Tab also refresh on demand.
#   Search needs macOS + Google Chrome for tabs/history; Downloads/CoCo search works anywhere.
#   Optional: GUPPI_SEARCH_DIRS=/a:/b adds folders; GUPPI_LOCAL_INDEX_DB relocates the index.
```

A fresh install starts with a clean wheel (no seeded artifacts), so the gate passes immediately. Re-run the gate any time after you build or re-author — it is the definition of done (see `COCO.md`).

## Upgrade to 3.24.0 (from 3.23.x)

**RSI is now core.** The recursive self-improvement engine — previously account-only — ships as a seeded module (`seeds/rsi/`, separate `GUPPI_RSI_ENGINE` database). `BOB_AGENT` is reconciled to its live delivery spec (it had drifted to a stale web-search scout), and the wheel gains the `RUN_TARGET_LIFECYCLE` + `BUILD_SUBSTRATE` bridge procs Bob calls. This **supersedes** the 3.23.0 note below that RSI was intentionally not packaged.

```bash
git pull
# Wheel: reconciled Bob + new bridge procs (CREATE OR REPLACE, safe to re-run).
snow sql -f seeds/engine/03_procs.sql
snow sql -f seeds/engine/05_agents.sql   # requires an active warehouse

# RSI engine (separate GUPPI_RSI_ENGINE db). Run from the repo root.
snow sql -f seeds/rsi/01_schema.sql
snow sql -f seeds/rsi/02_prereqs.sql     # ACCOUNTADMIN: compute pool + Cortex — required
snow sql -f seeds/rsi/03_procs.sql
# snow sql -f seeds/rsi/04_commit_loop.sql  # OPTIONAL git PR loop — set the token out-of-band first
snow sql -f seeds/rsi/05_workflows.sql
```

Additive — no artifact rows are rewritten. The engine is optional-but-additive (the wheel runs without it); delegation-grade (L9.0), net-positive (L9.1) gated. See the `rsi` skill + `references/maturity-model.md`.

## Upgrade to 3.23.0 (from 3.22.x)

```bash
git pull
# Engine seeds are CREATE OR REPLACE — safe to re-run (03_procs.sql self-heals the version stamp to 3.23.0).
snow sql -f seeds/engine/03_procs.sql

# Widget library (GUPPI_LIB) — grant-once/ACCOUNTADMIN, idempotent. Creates GUPPI_LIB_STEWARD,
# the LIB schema + WIDGET_FILES stage + PARSE_DICOM, and the least-privilege family grants
# (clears any residual USAGE->PUBLIC, current + future).
snow sql -f seeds/library/01_widget_library.sql
for f in assets/widgets/*.sql; do snow stage copy "$f" @GUPPI_LIB.LIB.WIDGET_FILES/ --overwrite; done
snow sql -f seeds/content/widget_catalog.sql

# Reference / self-check
snow sql -f seeds/upgrades/3.22.0-to-3.23.0.sql
```

Additive only — no artifact rows are rewritten. Ships the canonical **GUPPI_LIB widget library**
(reverses 3.22.0's type-only stance): the plugin is now the source of truth and a live `GUPPI_LIB.LIB`
is a deployment of it. Widgets come in two forms — an object-widget (`W-1` `PARSE_DICOM`, a runnable UDF)
and file-widgets (`W-4..W-10` build templates at `@GUPPI_LIB.LIB.WIDGET_FILES`). The library is
least-privilege: `GUPPI_LIB_STEWARD` owns the schema/stage/objects; the Guppi family consumes
(VIEWER read / CONTRIBUTOR+ADMIN run); never PUBLIC. Also repairs a pre-existing version-stamp drift
(the engine `PUBLISH_PLUGIN_VERSION` had lagged at 3.21.1). The RSI engine is intentionally **not**
packaged here (its PrPr Cortex Workflow Automation should not be a hard plugin dependency pre-GA).

## Upgrade from 2.0.0

```bash
git pull
# Engine seeds are CREATE OR REPLACE / MERGE — safe to re-run
snow sql -f seeds/engine/01_schema.sql
snow sql -f seeds/engine/02_rules.sql
snow sql -f seeds/engine/03_procs.sql
snow sql -f seeds/engine/04_semantic_view.sql
snow sql -f seeds/engine/05_agents.sql
snow sql -f seeds/engine/06_bond.sql

# One-time upgrade migration
snow sql -f seeds/upgrades/2.0.0-to-3.0.0.sql
```

The upgrade script:
- Renames FLYWHEEL → GUPPIWHEEL if needed
- Normalizes TYPE values to UPPERCASE
- Renames stages (spark → Initiate, active → Research, told → Narrated, etc.)
- Updates PLUGIN_VERSION to 3.0.0

It does **NOT** touch your ARTIFACTS rows beyond TYPE/STAGE normalization. Your initiatives, briefs, and audits remain.

## Upgrade to 3.22.0 (from 3.21.x)

```bash
git pull
# Engine seeds are CREATE OR REPLACE / MERGE — safe to re-run.
# 01_schema.sql MERGEs the new WIDGET row into TYPE_REGISTRY; 04_semantic_view.sql
# bumps the type enumeration 14 -> 15.
snow sql -f seeds/engine/01_schema.sql
snow sql -f seeds/engine/04_semantic_view.sql

# Existing installs do NOT re-run bootstrap, so the WIDGET id-allocator row + verify
# live in the upgrade file (insert-if-missing; will not reset an advanced counter).
snow sql -f seeds/upgrades/3.21.1-to-3.22.0.sql
```

Additive only (RULE-019) — no artifact rows are rewritten. Adds the **WIDGET** artifact
type: a governed pointer to a reusable building block (impl lives at `content.pointer.ref`,
default `GUPPI_LIB.LIB`). Type-only in 3.22.0 — no widget implementations shipped then.
**Superseded in 3.23.0:** the canonical `GUPPI_LIB` widget library now ships with the plugin (see *Upgrade to 3.23.0* above).

## Upgrade to 3.21.0 (from any 3.x)

```bash
git pull
# Engine seeds are CREATE OR REPLACE / MERGE — safe to re-run.
# 01_schema.sql adds DIRECT_DML_TRIPWIRE_V + NARRATIVE_TEMPLATE_ADOPTION_V and the 8th
# conformance check; 03_procs.sql adds RETAG_PRODUCT + RESYNC_ID_SERIES and self-heals
# the version stamp.
snow sql -f seeds/engine/01_schema.sql
snow sql -f seeds/engine/03_procs.sql

# Then run the post-upgrade audit (read-only; additive migration, RULE-019)
snow sql -f seeds/upgrades/3.20.1-to-3.21.0.sql
```

Additive only — no artifact rows are rewritten. The audit in the migration reports four
things worth acting on:

- **`GUPPI_CONFORMANCE_V`** now has 8 checks (was 7). Every row must read PASS.
- **`DIRECT_DML_TRIPWIRE_V`** — ungoverned writes to the substrate. On an established
  account expect historical rows; they are forensics, not a blocker.
- **`NARRATIVE_TEMPLATE_ADOPTION_V`** — untemplated narratives. A large `LEGACY` cohort is
  normal and grandfathered; only `NEW (must fix)` gates conformance.
- **Latent counter drift** — any ID series whose `NEXT_SEQ` has fallen at or below the max
  live ID *will re-issue an ID that is already in use* on the next allocation. Repair each
  with `CALL GUPPIWHEEL.PUBLIC.RESYNC_ID_SERIES('<ENTITY>', '<reason>')`. This query found
  six additional desynced series on the origin account beyond the one already known, so it
  is worth running even if nothing looks broken.
  **Superseded in 3.32.0:** IDs are derived from data (`ID_SERIES_V`), so there are no counters to
  drift and `RESYNC_ID_SERIES` is a no-op. Apply `seeds/upgrades/3.31.0-to-3.32.0.sql` instead.


## What you get

```
GUPPIWHEEL.PUBLIC
├── ARTIFACTS              -- single source of truth (every type)
├── RULES                  -- governance as data (RULE-013..029 + STG/CMP/QAL/TMG)
├── VIOLATIONS             -- where broken rules land
├── ID_SERIES_V            -- derived ID series (prefix + MAX in data -> NEXT_ID); ID_CONVENTIONS deprecated 3.32.0
├── INITIATIVE_STEPS       -- Rocky step logs
├── PRODUCTS               -- product groupings (used by viewer)
├── ARTIFACT_LAUNCHES      -- audit log of every artifact open
├── PLUGIN_VERSION         -- what's installed
├── @ARTIFACT_ASSETS       -- internal stage for HTML/PDF bytes
├── DUPLICATE_ID_SCREAM_V  -- RULE-029 tripwire (always 0 rows)
├── GROUNDING_HEALTH_V     -- Stewart's senses: orphans, noncanonical types/stages, dead refs
├── GUPPI_CONFORMANCE_V    -- the conformance gate (every row PASS = you got Guppi)
├── DIRECT_DML_TRIPWIRE_V  -- RULE-028/029 detective control: ungoverned writes, keyed on QUERY_TAG
├── NARRATIVE_TEMPLATE_ADOPTION_V -- narratives with no template (undefined render structure when shared)
├── CREATE_ARTIFACT proc   -- the SINGLE gated write path (gap-free IDs; direct INSERT revoked)
├── ADVANCE_STAGE proc     -- universal stage gate
├── SUBMIT_INITIATIVE proc -- queue work for Rocky
├── ROCKY_EXECUTE proc     -- Rocky's per-cycle handler
├── PUBLISH_ARTIFACT proc  -- register a launchable
├── RETAG_PRODUCT proc     -- governed PRODUCT_ID change (admin) — the share boundary
├── CREATE_PRODUCT proc    -- register a product + its unique ID stem (SET_PRODUCT_PREFIX = admin override)
├── STEWART_AUDIT proc     -- read-only grounding/hygiene scan (writes one AUDIT artifact)
├── PROPOSE_CORRECTION proc -- file a fix proposal as a STORY (never auto-applied)
├── GET_ARTIFACT_LAUNCH    -- resolve to URL/identifier (presigned + audited)
├── GUPPIWHEEL_SV          -- semantic view for Cortex Analyst
├── ROCKY_AGENT            -- web-search-only research agent
├── GUPPIWHEEL_COWORK_AGENT -- user-facing dispatch agent
├── STEWART_AGENT          -- Stewart: propose-only grounding sub-agent
├── BOB_AGENT              -- Bob: Guppi's delivery agent (narrate / author / build substrate / run RSI lifecycle; via app / DATA_AGENT_RUN)
├── BOB_EXECUTE proc        -- Bob: model bake-off + cross-judge → winner NARRATIVE
├── RUN_TARGET_LIFECYCLE    -- wheel→RSI bridge: triggers the RSI_ONBOARD workflow (human-gated)
├── BUILD_SUBSTRATE proc    -- Bob authors a target's eval substrate into its Epic
├── MODEL_CATALOG          -- enabled models for the bake-off (RULE-023, foundation-model agnosticism)
└── ROCKY_TASK             -- serverless 5-min cycle running ROCKY_EXECUTE

Roles: GUPPIWHEEL_ADMIN > GUPPIWHEEL_CONTRIBUTOR > GUPPIWHEEL_VIEWER
(direct INSERT on ARTIFACTS is revoked even from ADMIN — writes flow only through procs)

GUPPI_LIB.LIB   -- widget library (ships in 3.23.0; steward-owned, least-privilege)
├── PARSE_DICOM        -- W-1 object-widget: runnable header-parse UDF
├── @WIDGET_FILES      -- W-4..W-10 build-template file-widgets (rendered, then CREATE'd)
└── (the W- WIDGET artifacts in the wheel point here via content.pointer)
Role: GUPPI_LIB_STEWARD owns it; GUPPIWHEEL_VIEWER reads, CONTRIBUTOR/ADMIN run.

GUPPI_RSI_ENGINE.CORE   -- RSI engine (Level 9 · Recursion); ships in 3.24.0, separate db, RSI_ENGINE-owned
├── RSI_RUNS              -- iteration ledger (baseline + candidates, decision, score) — ships EMPTY
├── RSI_TARGET_PROFILE    -- per-target objective/guard + FQN step bindings (domain-agnostic) — ships EMPTY
├── EXPERIENCE_CARDS / CARD_USAGE  -- the loop's endogenous memory
├── AUDIT_FLAGS           -- what shipped / awaits human merge (commit, PR, TARS)
├── RSI_NOISE_MEASUREMENTS -- measured eval noise (set the accept margin from data, not a guess)
├── RSI_* procs           -- domain/metric-agnostic engine (decide/log/narrate/measure/provision/cards)
├── RSI_LOOP workflow     -- RIGHT: improve an artifact against its objective (gated)
└── RSI_ONBOARD workflow  -- LEFT: initiative → self-improving target (human-gated)
Role: RSI_ENGINE owns + executes. Instances (specific targets) are initiatives, never seeded.
```

## Architecture principles

- **RULE-013 Headless First** — every output is an artifact. Render FROM artifacts.
- **RULE-014 Status Ownership** — submitter sets Initiate; agent sets Research/Built/Published.
- **RULE-015 Collaboration Tags** — `metadata.tagged_users` for routing.
- **RULE-016 No Self-Spawning** — agents never enqueue work for themselves.
- **RULE-017 Separation of Execution** — Cowork dispatches, Rocky researches.
- **RULE-018 Launchables Live in the Wheel** — bytes belong in `@ARTIFACT_ASSETS`, never in local file paths.
- **RULE-027 Doctrine Authority** — sub-agents (e.g. Stewart) PROPOSE via artifacts; only the human/orchestrator changes doctrine (RULES, SUPERSEDED_BY, serving surfaces).
- **RULE-029 Uniqueness** — no duplicate IDs, ever. Enforced procedurally (Snowflake does not enforce PK/UNIQUE); watched by `DUPLICATE_ID_SCREAM_V`.

## Universal launch model

NARRATIVE / APP / MODEL / DASHBOARD artifacts all carry one shape:

```
metadata.launch = {
  app_type: 'cortex_agent' | 'streamlit' | 'spcs_service' | 'native_app'
            | 'external_url' | 'static_html' | 'pdf'
  identifier?: 'DB.SCHEMA.OBJECT_NAME'
  url?: 'https://...'
  stage_path?: '@GUPPIWHEEL.PUBLIC.ARTIFACT_ASSETS/...'
  default_ttl_seconds?: 3600
}
```

`GET_ARTIFACT_LAUNCH(artifact_id)` resolves any of these to the right thing — presigned URL, identifier, external URL — and logs every call to `ARTIFACT_LAUNCHES` for audit.

## Per-product sharing (Vert)

The wheel packages any product's artifacts as a Secure Data Share to specific accounts. The boundary is the controlled `ARTIFACTS.PRODUCT_ID` (FK to `PRODUCTS`), **not** the folksonomy tag. `guppi` is the platform's own self-meta product; customers/prospects are their own products.

**Confidentiality is enforced at three levels:**
- **Row** — `PRODUCT_ID` decides which artifacts are in a product's share.
- **Field** — share views select an explicit safe field set and strip the `internal` namespace (`CONTENT:internal.*`, `METADATA:internal.*`); raw `METADATA` is never shared. Internal commentary belongs in `METADATA:internal`.
- **Persistence** — the same line governs Bond/memory: record principles, never customer payloads.

`PRODUCT_SHARE_LEAK_V` (in `GUPPI_CONFORMANCE_V`) is the tripwire — it flags any guppi artifact whose *subject* is a customer (`CONTENT:target`/title) or that still carries an `internal` key. Must be 0. It keys on subject, not topical tags, so a roadmap story that merely mentions a customer is not flagged.

**The recipe** (guppi is the template; a customer share is fill-in-the-blank):
```sql
-- 1) artifacts carry PRODUCT_ID='<product>' (CREATE_ARTIFACT stamps it from P_PRODUCT)
-- 2) a product-scoped secure view: row filter + safe field projection
CREATE OR REPLACE SECURE VIEW <PRODUCT>_SHARE_V AS
  SELECT ID, TYPE, STAGE, TITLE, OBJECT_DELETE(CONTENT,'internal','strategic_note') AS CONTENT,
         TAGS, PARENT_ID, PRODUCT_ID, CREATED_AT, UPDATED_AT
  FROM GUPPIWHEEL.PUBLIC.ARTIFACTS
  WHERE PRODUCT_ID='<product>' AND SUPERSEDED_BY IS NULL;
-- 3) the share + grants
CREATE SHARE <PRODUCT>_SHARE;
GRANT USAGE ON DATABASE GUPPIWHEEL TO SHARE <PRODUCT>_SHARE;
GRANT USAGE ON SCHEMA GUPPIWHEEL.PUBLIC TO SHARE <PRODUCT>_SHARE;
GRANT SELECT ON VIEW GUPPIWHEEL.PUBLIC.<PRODUCT>_SHARE_V TO SHARE <PRODUCT>_SHARE;
-- 4) add only that product's consumer account(s)
ALTER SHARE <PRODUCT>_SHARE ADD ACCOUNTS=<account_locator>;
```

**`PRODUCT_ID='<customer>'` means the artifact belongs to that product — not that it is customer-facing.** A customer share must additionally curate for customer-facing content (never ship internal strategy). The consumer lands the share in a distinct database (default `VERT.PUBLIC.*`, RULE-021), never auto-merged into their local wheel.

## Documentation

- See `COCO.md` for the tier contract and the conformance gate (read this first)
- See `CHANGELOG.md` for version history and breaking changes
- See `skills/guppiwheel/SKILL.md` for the full GuppiWheel concept
- See `skills/guppi/SKILL.md` for the viewer architecture
- See `skills/rsi/SKILL.md` for the RSI engine (Level 9 · Recursion) — topology, durable contracts, and honest maturity
- See `skills/guppi-slack-rep/SKILL.md` for the optional Slack representative recipe (a *suggestion* one Guppi makes to another — capability tier, not seed substrate)
- See `agents/rocky.md`, `agents/tars.md`, `agents/steward.md`, and `agents/bob.md` for agent behavior contracts
- See `references/maturity-model.md` and `references/trust-equation.md` for theoretical foundations

## Versioning

- Plugin version is in `.cortex-plugin/plugin.json` (`version` field)
- Live install version is in `GUPPIWHEEL.PUBLIC.PLUGIN_VERSION`
- The two are kept in sync via `seeds/engine/01_schema.sql` (which inserts/updates the row on every engine run) and the SDLC preflight Check 11 drift detection
