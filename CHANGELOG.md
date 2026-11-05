# Changelog

All notable changes to guppi-platform are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [3.33.2] — 2026-11-05

### Changed — Search is the landing tab, sorts by last viewed, and finds more (PLAT-63, PLAT-64)

**Why.** A Google Slides deck titled "Workflows Product Overview" did not turn up for "cortex
workflows": every word had to match, the title lacked "cortex", and the deck sat as 18 near-duplicate
history rows (one per slide anchor) under noisier results.

- **UI:** Search is the first tab and the default view. A sort control orders results by **last
  viewed / updated** (default) or best match; Wheel artifacts are merged into that order.
- **Any-word fallback:** exact (all-words) matches come first; pages whose title has any of your words
  are added and tagged `partial`. In Recent order they interleave by date.
- **One row per page:** history is keyed on the normalized URL (no `#fragment`; no `?query` on Google
  Docs/Drive), visit counts summed, and the best title kept. Auth/redirect plumbing
  (`/oauth/authorize`, Okta token redirects, `google.com/url`) is dropped. 9.4k history rows became 5.0k pages.
- **Open tabs** inherit the real title and last-visit time from history (5 of 88 showed only the hostname).
- **History accumulates** instead of being replaced by the newest 2,000 pages per profile. Chrome keeps
  only ~90 days, so the index outlives it; older pages cannot be recovered, and bookmarks reach back further.

### Fixed
- Bookmarks Chrome has never opened store `date_last_used` as the truthy string `"0"`, so they were
  stamped with the sync time (1,940 of 2,204). They now use date added, or sort last when unknown.
- A search for any word of a multi-word query no longer returns nothing when an exact match is scarce.

### Notes
- Titles, URLs and extracted text only: slide and page bodies are not searched. No schema change.

## [3.33.1] — 2026-10-29

### Changed — local search index refreshes once a day, not on every Search open (PLAT-63)

**Why.** A tab you did not keep open for a day does not need indexing, and files only need the
day's delta. Refreshing tabs on every Search open added work for no benefit.

- `python3 skills/guppi/local_search.py --sync [--force]` runs the incremental sync and prints one JSON
  line. Schedule it daily (cron, launchd, or a CoCo Desktop automation). Files are already a delta by
  (mtime, size); deleted files are pruned.
- Opening Search no longer refreshes tabs. The index builds once on first use; after that it changes on
  the daily sync, the Re-index button, or Close Tab.
- Tabs closed since the last sync still show as Open Tab until the next sync; Jump falls back to
  opening the URL.

## [3.33.0] — 2026-10-29

### Added — Guppi viewer Search tab over local content (PLAT-63, PLAT-64, PLAT-65)

**Why.** Hundreds of open and historical Chrome tabs plus large Downloads and CoCo folders meant
hunting for the deck or doc you already made. One local index replaces the tab pile.

- **`skills/guppi/local_search.py`** — SQLite FTS5 index at `~/.snowflake/cortex/guppi_local_index.db`
  (stdlib only, outside git). Sources: open Chrome tabs (osascript), Chrome History + Bookmarks across
  profiles (lock-safe temp copy), `~/Downloads`, `~/.snowflake/cortex`
  skills/plugins/workspace. HTML decks indexed by title, headings and body. Incremental by
  (mtime, size). A transient osascript failure keeps cached tabs.
- **Search tab** (`/` to jump) with source pills + counts, Re-index, per-source actions (Jump to / Close
  Tab, Open URL, Open, Open in CoCo, Finder) and Wheel artifacts merged in client-side.
- **API:** `GET /api/local/search`, `POST /api/local/reindex`, `POST /api/local/action`.
  `--render` embeds `window.__LOCAL_SEARCH__` so the static snapshot filters offline.

### Security
- Viewer now binds **127.0.0.1** (was `0.0.0.0`). `/api/local/*` requires a loopback Host and
  same-origin requests, and actions apply only to indexed items.

### Notes
- Titles, URLs and extracted text only; history page bodies and PDF/Office text are not indexed.
- Tabs and history need macOS + Google Chrome. No schema change: no upgrade script.

## [3.32.0] — 2026-10-07

### Changed — IDs are derived from data; ID_CONVENTIONS counters retired (PLAT-61)

**Why.** An ID depended on three tables plus a stored counter: `TYPE_REGISTRY` built an entity key,
`ID_CONVENTIONS` held prefix + `NEXT_SEQ` (no uniqueness, no single row per entity, silent
auto-registration), and `PRODUCTS` separately decided whether the product was stamped. Stored counters
drift, which is why `RESYNC_ID_SERIES`, the collision error, WHEEL's auto-resync and the Aug-14
duplicate-ID incident existed. Live symptoms: AUDIT had 4 registry rows with 3 prefixes; `GUPPI-` was
shared by STORY and DEFECT (the next guppi defect would have been the existing GUPPI-3); product
`platform` minted a stray `PLATFORM-` defect series; and products with an ID series but no `PRODUCTS`
row were born untagged (46 stories across 5 products on the origin account).

- **No counters.** The next number is `MAX(existing)+1` for the prefix, from the new **`ID_SERIES_V`**
  (the one definition). `CREATE_ARTIFACT` reads it **inside** the `CHAIN_HEAD` row lock that already
  serializes every insert, so concurrent writers cannot collide. Superseded rows still count, so an ID
  is never reused. Only strictly `<PREFIX><digits>` IDs count (slug IDs and longer prefixes never interfere).
- **Prefixes in two places.** Global types: `TYPE_REGISTRY.ID_PREFIX` (now a real prefix; NULL = explicit
  slug ID required; MODEL/DASHBOARD mint in `APP-`). STORY/DEFECT: new **`PRODUCTS.ID_PREFIX`** stem +
  new `TYPE_REGISTRY.PRODUCT_ID_SUFFIX` (STORY `''`, DEFECT `'D'`): `PLAT-62`, `PLAT-D9`, `GUPPI-D1`.
- **Fail loudly.** Unregistered product, product without a stem, missing product on a product-scoped
  type, or a numbered type without a prefix -> error with a hint. No auto-registration.
- **`CREATE_PRODUCT`** now sets a unique stem: default = id upper-cased, alphanumerics only
  (`my-product` -> `MYPRODUCT`, the same names auto-registration produced); refuses a stem already in
  use. New admin **`SET_PRODUCT_PREFIX(product, stem, reason)`** (logged to VIOLATIONS) for shorter stems.
- New read-only **`PREVIEW_NEXT_ID(type, product)`** and **`WHEEL('preview', ...)`**.
- **Retired:** `NEXT_SEQ` allocation, the collision branch, WHEEL auto-resync, `WHEEL_ADMIN resync`.
  `RESYNC_ID_SERIES` is a no-op (kept so callers don't break). `ID_CONVENTIONS` is DEPRECATED and
  read-only for one release, then dropped.
- Stewart (`PROPOSE_CORRECTION`) files proposals under product `guppi` (+ `stewart` tag) instead of the
  non-product key `STEWART`.
- `OPS_DIGEST_V`: registry checks replaced by `product_prefix_shared`, `product_missing_prefix`,
  `duplicate_artifact_ids`.

### Data (seeds/upgrades/3.31.0-to-3.32.0.sql, applied 2026-10-07)

- Stems derived per account (keep the existing story stem, else the CREATE_PRODUCT default); no product names in the repo. On the origin account: 26 products, 3 account-local overrides via SET_PRODUCT_PREFIX semantics; RSI/Stewart fold
  into `guppi`). Registered 4 products that owned a story series but had no PRODUCTS row; tagged their
  29 artifacts via `ASSIGN_PRODUCT` on each root (all previously untagged; nothing overwritten).
- Parity: `ID_SERIES_V` matched an independent regex MAX+1 on all 65 series. It agreed with every
  correct old counter (INIT-154, E-51, NAR-119, APP-19, W-19) and exposed a wrong one (INCIDENT counter 5;
  no `INC-<n>` exists).
- The upgrade's own `TYPE_REGISTRY` UPDATEs appear in `DIRECT_DML_TRIPWIRE_V` (7 rows): expected,
  audited migration DML.

### Security finding (PLAT-D9, decision pending)

- A schema **future grant** (2026-09-18) gives `USAGE` on **every** new `GUPPIWHEEL.PUBLIC` procedure to
  `RSI_APP_READER` and `RSI_ENGINE`, and it re-fires on every `CREATE OR REPLACE`. Admin and human-gate
  procs are exposed (incl. `FORGE_APPROVE`). This release revokes it from the procs it touches
  (`WHEEL_ADMIN`, `SET_PRODUCT_PREFIX`, `RESYNC_ID_SERIES`, `PROPOSE_CORRECTION`) and the seeds now
  re-revoke after each create. All 54 procs' grants verified identical to pre-deploy. Replacing the blanket
  future grant needs an owner decision.

## [3.31.0] — 2026-10-06

### Changed — operational layer: one front door, server-side, client-aware (PLAT-60)

**Why.** A two-day product build recorded nothing in the wheel. Measured in CoCo Desktop: plugin hooks
*do* run, but from the workspace cwd (so the relative `bash hooks/lifecycle.sh` never resolved), matchers
are case-sensitive, and hook `systemMessage` output never reaches the agent (only `block` is enforced,
with its reason hidden). Session state lived in a local JSON only hooks wrote. Skills still taught writes
to the retired `GUPPI` database, including hand-incrementing `ID_CONVENTIONS.NEXT_SEQ`.

- **`WHEEL(verb, args)` — the single operational front door** (`seeds/engine/09_wheel_front_door.sql`).
  Verbs `context`, `open`, `story`, `ship`, `capture`, `plan`, `reparent`, `help`. A thin
  `EXECUTE AS OWNER` router over the existing governed procs; adds no write path (RULE-029).
  - `open` **reuses** the best existing initiative/epic for a product (title similarity + product +
    product-children), mints new only with `force` + reason.
  - `story`/`open` auto-call `RESYNC_ID_SERIES` once on an allocation collision (forward-only, logged).
  - `ship` advances via `ADVANCE_STAGE` (NULL override — never smuggle a note into the override arg),
    records the note in `CONTENT.shipped[]`, clears the product's capture debt.
  - `capture` inherits the parent's product (`PUBLISH_ARTIFACT` has no product arg; captures were born
    untagged). NULL-safe binds (Snowpark sends Python `None` as `'None'`).
- **`WHEEL_ADMIN(merge|resync|retag)`** — admin repairs, granted to `GUPPIWHEEL_ADMIN` only (wrapping
  them in owner-rights `WHEEL` would hand admin power to contributors).
- **`WHEEL_CONTEXT`** — per-user current initiative/story/product/client, server-side. Replaces
  `~/.snowflake/cortex/.guppi-platform-state.json` as the source of truth (now a cache at most).
- **`CLIENT_CAPABILITIES`** — measured per-client hook/memory behaviour (Desktop row from the 2026-10-06
  probe; CLI row partially measured). `context` returns it plus guidance.
- **Evidence-based capture** (`seeds/engine/10_reconcile.sql`): `PRODUCT_FOOTPRINT`, `WORK_EVIDENCE_V`
  (DEPLOY = `ALTER WORKSPACE ... ADD LIVE VERSION`, AGENT_RELEASE, SCHEMA from `QUERY_HISTORY`),
  `WHEEL_RECONCILE` + hourly `WHEEL_RECONCILE_TASK` -> `CAPTURE_DEBT`, `CAPTURE_DEBT_V`, `OPS_DIGEST_V`
  (debt, tripwire, stale Building stories, ID-registry conflicts, unregistered products). Replay over
  2026-10-04..06 found 15 deploys + 11 agent releases + 34 schema changes with no wheel record.

### Fixed

- **`DIRECT_DML_TRIPWIRE_V` false positives.** LANGUAGE SQL procs bind `:P_*` (not `?`), and the view
  matched any DML that *mentioned* a protected table. 27 of 38 hits over 14 days were proc-internal,
  burying real raw writes (a RULES edit, a DELETE of an initiative). Now excludes `:P_*`/proc-local
  binds and judges the DML **target**. `COPY GRANTS` added (CREATE OR REPLACE dropped 8 SELECT grants).
- **Hooks.** Plugin hook commands use an absolute path. `pre-write` no longer blocks on the local cache
  (in Desktop the block reason is invisible and the cache is never written); it records capture debt.
- **Skills taught the retired `GUPPI` DB.** `wheel` rewritten as the only operational skill; `guppi`
  reduced to viewer + concepts (and given the front-matter it lacked); `build-protocol` wired to `WHEEL`
  with an honest hook note; `guppi-dist` retired (dead bundle, half its files missing); legacy
  `guppi/*/README.md` marked. Removed the instruction to hand-increment `NEXT_SEQ` (the Aug-14
  duplicate-ID failure mode). `tars-trust-auditor` human vote and `guppiwheel-bootstrap` event now go
  through `UPDATE_OWN_ARTIFACT` / `CREATE_ARTIFACT` instead of raw `UPDATE`/`INSERT`.
- **Version drift.** 3.30.0 was in `plugin.json` only; 03_procs stamp, README and live `PLUGIN_VERSION`
  were at 3.29.0. All four mirrors now 3.31.0.

### Data repairs (via governed procs, 2026-10-06)

- `MERGE_ARTIFACTS('INIT-153','INIT-70')` — duplicate initiative minted during this work.
- `CREATE_PRODUCT('chemlens')` + `RETAG_PRODUCT` x26 — CHEMLENS-1..24, E-50, INIT-152 had NULL
  `PRODUCT_ID` because `chemlens` was unregistered (CREATE_ARTIFACT used it only to pick the ID series).
- `RESYNC_ID_SERIES('STORY_NGC')`. Filed `PLATFORM-1` for the ID-registry conflicts (duplicate `AUDIT`
  rows, `GUPPI-` prefix shared by 3 entities, `platform` vs `DEFECT_PLAT` key) — needs an admin decision.

## [3.30.0] — 2026-09-30

### Changed — customer-name guard: one list, one script, can't-forget install

- **One list.** New `GUPPIWHEEL.PUBLIC.CUSTOMER_TERMS_V` = manual terms (`CUSTOMER_SUBJECT_TERMS`, `ACTIVE`) + every customer account the wheel already records (`ARTIFACTS.METADATA:account`) − exclusions (`ACTIVE = FALSE` rows). A customer is protected as soon as their work carries an account; nobody has to remember to register them. `PRODUCT_SHARE_LEAK_V` and the git guard now read the same view (previously each read the hand-maintained table only). Derived terms under 4 chars are dropped so a stray short value can't block every commit.
- **One script, three moments.** `hooks/no-customer-names.sh` now also runs at `pre-push` and via `--range <revs>`, scanning **every commit's added lines and message** — history ships, not the net diff, so a name added then removed is still caught, as is a commit made with the bypass or while the guard failed open.
- **Fail posture.** Still fails closed on a match everywhere. On an internal error it stays fail-open at commit time but is now fail-**closed** at push time (last gate before the public remote). Term cache refresh tightened from 7 days to 1.
- **Pinned connection.** The guard resolves `GUPPI_WHEEL_CONNECTION` > `git config guppi.connection` > `SNOWFLAKE_CONNECTION_NAME` > default. Previously it used only the default connection, which may point at an account with no wheel — the cache then silently never refreshed.
- **Install once per clone, nothing to copy:** versioned `.githooks/` wrappers → `git config core.hooksPath .githooks && git config guppi.connection <conn>`. Edits to the guard take effect immediately (no stale copies in `.git/hooks`).
- **`sdlc-preflight` is now a caller, not a second implementation:** Check 4 verifies `core.hooksPath` is set and runs the guard with `--range origin/main..HEAD`.
- Block message now explains excluding a public name via an `ACTIVE = FALSE` row (deleting a manual row is no longer sufficient once names are also wheel-derived).

### Added — neutral loop kernel + Demo Forge (PLAT-59)

- `seeds/loop/` — `GUPPI_LOOP_ENGINE.CORE`: bounded, durable, resumable step-loop runtime (run ledger, step journal with idempotency/replay, budget/circuit-breaker, no-progress detection, durable gate). RSI = Reflection config, Demo Forge = ReAct config over one runtime.
- Demo Forge: `FORGE_BUILDER` (writes only in `DEMO_FORGE_SANDBOX`), `FORGE_EXEC` sandbox guard, `DEMO_FORGE` workflow, `FORGE_LAUNCH` (Bob proposes) / `FORGE_APPROVE` (human GOes), per-run AUDIT artifact, TTL reaper, build-plan step-contract WIDGET. Bootstrap order added to `guppiwheel-bootstrap`.

## [3.29.0] — 2026-09-25

### Fixed — chronic duplicate-initiative bug (RULE-031 hard block)

- `SUBMIT_INITIATIVE`'s dedup gate only compared `TITLE`+`HYPOTHESIS` via `AI_SIMILARITY`, missing explicit textual references to a live `INIT-N`/`RES-N` sitting in the submitter's own `INSTRUCTIONS`/`HYPOTHESIS`. Root incident: `INIT-145`'s own instructions literally said "under initiative INIT-119", but scored only **0.469** similarity — well under the 0.80 threshold — so the existing overridable HOLD never fired.
- Added a new **EXPLICIT-REFERENCE HARD BLOCK** to `SUBMIT_INITIATIVE`: regex-scans `HYPOTHESIS`+`INSTRUCTIONS` for `INIT-\d+`/`RES-[\w-]+`/`E-\d+` patterns, resolves matches to their owning live `INITIATIVE` via a `PARENT_ID` chain walk (handles refs like `RES-119-ROCKY` resolving up to `INIT-119`), and returns `BLOCKED` with **no `P_FORCE` override** — unlike the existing semantic-similarity HOLD, an explicit self-reference is a deterministic signal with no legitimate override case.
- Extended the same explicit-reference check to `ROCKY_EXECUTE` as a defense-in-depth safety net: if a queued initiative bypasses `SUBMIT_INITIATIVE` (e.g. a future direct-insert path) and its own hypothesis/instructions self-reference another live initiative, Rocky flags it (writes a lightweight `RESEARCH` flag artifact, advances stage so it leaves the poll queue) instead of compounding the duplicate with a full research write.
- Reinforced `GUPPIWHEEL_COWORK_AGENT` orchestration instructions with an explicit pre-flight checkpoint: if the user names an existing `INIT-N` to attach work to, the agent must call `create_artifact` with that `P_PARENT_ID`, never `submit_initiative` — regardless of how novel the new topic sounds. Redeployed as a new agent version, preserving the live `claude-sonnet-5` orchestration model.
- Updated `RULE-031` to document the two distinct dedup gates (overridable similarity HOLD vs. non-overridable explicit-reference BLOCK).
- Reconciled the live duplicate via `MERGE_ARTIFACTS('INIT-145', 'INIT-119', ...)`: `INIT-145` superseded, `RES-145-ROCKY` re-parented under `INIT-119`.
- Verified: explicit reference without force → `BLOCKED`; explicit reference with `P_FORCE=TRUE` + reason → still `BLOCKED` (no bypass); genuinely unrelated new topic with no explicit reference → submits normally (no false positives).

## [3.28.0] — 2026-09-18

### Added — `REPARENT_ARTIFACT` (owner-scoped self-serve re-parenting)

- New governed proc `GUPPIWHEEL.PUBLIC.REPARENT_ARTIFACT(P_ARTIFACT_ID, P_NEW_PARENT_ID)` (`LANGUAGE SQL`, `EXECUTE AS OWNER`), granted USAGE to `GUPPIWHEEL_CONTRIBUTOR` (which `GUPPI_BUILDER` inherits). Mirrors `UPDATE_OWN_ARTIFACT`'s owner gate: a contributor can set `PARENT_ID` on an artifact **they own** (`OWNER = CURRENT_USER()`); calls against others' artifacts return `DENIED`. Pass `NULL`/`''` to unlink (top-level).
- **Hash-chain safety:** `PARENT_ID` is part of the birth-hash bundle, but the proc deliberately does **not** recompute `ROW_HASH`. Per the attestation model (see `VERIFY_CHAIN` header), an in-place edit that leaves `PREV_HASH`/`ROW_HASH` untouched is a legitimate governed edit — the same pattern `MERGE_ARTIFACTS` uses to re-parent children. The structural chain stays intact; the row simply appears in `VERIFY_CHAIN.modified_since_birth` (informational, never a failure). Recomputing the hash would shatter the `prev→row` linkage for every later row.
- **Guards:** artifact must exist, be LIVE, and be a single row (duplicate-ID refusal, like `RETAG_PRODUCT`); parent must exist and be LIVE; no-op refusal when already parented that way; and a `CONNECT BY` cycle/self guard (the new parent may not be the artifact or any of its descendants).
- Used to formally link `INIT-93`/`INIT-94`/`INIT-95` under `INIT-89` (TCH Meningitis-from-Ultrasound gap sub-initiatives), replacing the naming-only convention with a structural `PARENT_ID` relationship.

## [3.27.0] — 2026-09-18

### Fixed — `run_target_lifecycle` "Unknown function BOB_WRITE_EPIC_STORIES"

- `run_target_lifecycle` delegates to `SYSTEM$RUN_AUTOMATION('…RSI_ONBOARD…')`, and that automation's `execute_as_role` is `RSI_ENGINE`. `RSI_ENGINE` had USAGE on `BUILD_SUBSTRATE` but **not** on `BOB_WRITE_EPIC_STORIES`, so the lifecycle failed at the authoring step with `Unknown user-defined function` (missing USAGE masked as unknown). Added the missing grant (mirrors the existing `BUILD_SUBSTRATE` → `RSI_ENGINE` grant) in `seeds/engine/03_procs.sql`. Verified: `RUN_TARGET_LIFECYCLE('…','INIT-137','rwe-agent',…,'do-not',…)` now returns `write_epic_stories=ok` and stops at `provision_gate=await_human`.

### Added — `CREATE_PRODUCT` (inline "add new product" in Act 0)

- New governed proc `GUPPIWHEEL.PUBLIC.CREATE_PRODUCT(P_PRODUCT_ID, P_NAME, P_DESCRIPTION)` (`EXECUTE AS OWNER`): registers a new product in `PRODUCTS` (rejects duplicate id), granted USAGE to `GUPPIWHEEL_CONTRIBUTOR`. The See-the-Loop Act-0 product picker now has an "+ Add new product…" option that derives a slug id from the name, creates the product, and assigns it to the initiative in one step.

### Changed

- Four-way version bump to 3.27.0 + `PUBLISH_PLUGIN_VERSION` stamp.

## [3.26.0] — 2026-09-18

### Added — Product assigned in-flow (governed `ASSIGN_PRODUCT`)

- New engine proc `GUPPIWHEEL.PUBLIC.ASSIGN_PRODUCT(P_ARTIFACT_ID, P_PRODUCT_ID)` (`EXECUTE AS OWNER`, in `seeds/engine/03_procs.sql`): validates the product against `PRODUCTS` (STATUS active, case-insensitive) and stamps `PRODUCT_ID` on the target artifact, **cascading recursively down the lineage** (initiative → research/epic/narrative → stories). Returns `{ok, updated_count}`. Granted USAGE to `GUPPIWHEEL_CONTRIBUTOR`; the app role auto-authorizes via the account's FUTURE PROCEDURES grant. Product becomes a first-class wheel attribute the user assigns in Act 0, retiring the app-side `PRODUCT_BY_INIT` hardcode.

### Fixed — Bob chat "(no answer)" on "run the target lifecycle"

- One-shot `DATA_AGENT_RUN` can't complete a `client_side_execute` tool call, so when Bob looked up `research_id`/`product` for the lifecycle the turn ended with no final text. Now the See-the-Loop app resolves those from the wheel (product via `ARTIFACTS.PRODUCT_ID`, research via the newest RESEARCH under the initiative) and injects them into Bob's chat context, so `run_target_lifecycle` runs directly server-side. The status route also replaces the bare "(no answer)" with a useful stalled message. (The general client-side tool loop remains a future option.)

### Changed

- Four-way version bump to 3.26.0 + `PUBLISH_PLUGIN_VERSION` stamp.

## [3.25.0] — 2026-09-18

### Added — Agent chat store (durable, multi-user conversation memory)

- New engine seed `seeds/engine/08_chat.sql`: `AGENT_CHAT_MESSAGES` (ships empty, persona-agnostic `AGENT` column for a future Riker/Will) plus governed `EXECUTE AS OWNER` procs `SAVE_CHAT_MESSAGE`, `GET_CHAT_HISTORY`, `CLEAR_CHAT_THREAD`. Threads are keyed by `(AGENT, USER_ID, INITIATIVE_ID)`; per-user isolation is enforced by the read proc filtering the passed `USER_ID` (the app derives it from the SPCS ingress header `sf-context-current-user`, since the owner-rights procs can't see the human via `CURRENT_USER()`). Writes are proc-mediated only (RULE-028) — no table DML granted to invoker roles; the app role auto-authorizes via the account's `FUTURE PROCEDURES` grant.

### Fixed — See-the-Loop Bob chat amnesia + Act-switch loss

- Bob's conversation now persists across Acts (0/1/2/How), page reloads, and devices. Root cause was a client-only, ephemeral thread wiped on every Act switch. Fix: the thread is scoped to the initiative and backed by the server store; the last-N turns are replayed into the agent `messages[]` array each turn. (Native Cortex threads are not usable on the `DATA_AGENT_RUN` SQL surface — sync returns no `thread_id`, background requires one and won't auto-create, and there's no SQL thread-create function; full threads are REST/PAT-only. Verified via spike on AWS us-west-2.)

### Changed

- Four-way version bump to 3.25.0 + `PUBLISH_PLUGIN_VERSION` stamp.

## [3.24.1] — 2026-09-18

### Added — Bob plugin awareness (Git-sourced agent skills)

`BOB_AGENT` is a server-side Cortex Agent: it only knew its own spec + tools, not
the guppi-platform doctrine that CoCo runs with. It now discovers that doctrine on
demand via **agent skills** attached from a Snowflake **Git repository** on this repo.

- **20 skills attached** (all except `sdlc-preflight`, whose dual-remote git push is
  human-gated). Source type is `GIT_INTEGRATION`, commit-pinned. Attachment is a
  **per-account** step (the git integration + commit hash are account-specific), so
  it is documented in `05_agents.sql` + the `rsi` skill rather than hard-seeded.
- **HARD CAPABILITY GUARDRAIL** added to Bob's orchestration instructions: he is
  read-only on direct SQL (the `code_toolset_all` sandbox runs SELECT/SHOW/DESCRIBE
  only); to create or change anything in the wheel he MUST call a governed tool
  (`write_epic_stories` / `write_narrative` / `build_substrate` / `run_target_lifecycle`);
  never raw DML; if a skill needs a capability he lacks, he REPORTS the gap instead of
  improvising. This closes the failure mode where Bob fell back to a raw `INSERT`.

### Fixed — recurring write-path regression (CREATE OR REPLACE drops grants)

Bob's authoring tools run `EXECUTE AS OWNER` procs, so an invoker only needs USAGE on
them — but `CREATE OR REPLACE PROCEDURE` **drops all grants**, and the 2026-09-09
hardening re-granted only the standard roles, silently removing the See-the-Loop app
role's (`RSI_APP_READER`) USAGE. That, not a missing privilege, is why Bob broke.

- **Durable fix:** grant the agent invoker role `USAGE ON FUTURE PROCEDURES IN SCHEMA
  GUPPIWHEEL.PUBLIC` so a proc replace re-applies USAGE automatically. Documented as an
  invoker-role convention in `03_procs.sql` (account-specific roles are not hard-seeded).

### Changed

- **`05_agents.sql` reconciled** to the live `BOB_AGENT` spec (8 tools + server-bound
  `tool_resources` + the guardrail); fixed stale "grounding scout / web_search only"
  header comments.
- **See-the-Loop app context header** (`bob-panel.tsx`) rewritten: the code sandbox is
  for read-only lookups; authoring is routed through Bob's governed tools.

## [3.24.0] — 2026-09-17

### Added — RSI engine as a core, seeded module (Level 9 · Recursion)

Guppi is an AI Lifecycle Platform, so recursive self-improvement is core — not a
side project. The RSI engine, previously live-only in one account, now ships as a
seed under `seeds/rsi/`, in a **separate** database (`GUPPI_RSI_ENGINE.CORE`) so
it stays cleanly decoupled from the wheel (`GUPPIWHEEL`).

- **New `seeds/rsi/` module** (applied by `guppiwheel-bootstrap` after `06_bond`):
  `01_schema.sql` (RSI_ENGINE role, `GUPPI_RSI_ENGINE` db + `CORE` schema, stage,
  6 tables — RSI_RUNS, RSI_TARGET_PROFILE, EXPERIENCE_CARDS, CARD_USAGE,
  AUDIT_FLAGS, RSI_NOISE_MEASUREMENTS), `02_prereqs.sql` (RSI_AUTO_POOL compute
  pool + `SNOWFLAKE.CORTEX_USER`), `03_procs.sql` (16 domain/metric-agnostic
  engine procs, per-proc verbatim `GET_DDL`), `05_workflows.sql` (`RSI_LOOP` +
  `RSI_ONBOARD` Cortex workflows, staged `main.py`).
- **Optional git PR loop** — `seeds/rsi/04_commit_loop.sql` ships the commit-loop
  infra (network rule, EAI, API integration, `RSI_GIT_PUSH`/`RSI_GIT_DELETE_BRANCH`)
  as **tokenless templates**: a placeholder secret and `<your-github-org>`. It is
  opt-in and never carries a real credential.
- **Wheel bridge procs** — `RUN_TARGET_LIFECYCLE` + `BUILD_SUBSTRATE` added to
  `seeds/engine/03_procs.sql` (GUPPIWHEEL.PUBLIC); these are the entry points
  `BOB_AGENT` calls to onboard/improve a target.
- **`skills/rsi/SKILL.md`** — engine doc: two-DB topology, the durable contracts
  (FQN-bound generic loop, three-tier human gate, measure-eval-noise discipline,
  artifact-as-recipe, preregistration), the Cowork/`code_toolset_all` caveat, and
  an **honest maturity** statement.

### Changed

- **`BOB_AGENT` reconciled** (`seeds/engine/05_agents.sql`) from a stale
  web-search scout to its live delivery spec — 8 tools: `web_search`,
  `write_epic_stories`, `write_narrative`, `build_substrate`,
  `run_target_lifecycle`, `flywheel_query`, `search_artifacts`, `code_toolset_all`.
- **Maturity model extended 7 → 9 levels** (`references/maturity-model.md`): added
  L8 Representation and L9 Recursion, with the L9 sub-ladder (9.0 delegation →
  9.1 net-positive → 9.2 ignition → 9.3 inflection). Autonomy is Level 7 (the RSI
  floor), and Level 4 Trust is the guardrail that keeps Recursion honest.
- **README + plugin metadata** repositioned to "AI Lifecycle Platform, Levels 2-9."

### Honest status

The engine is **9.0 (delegation)** — it runs the gated loop end to end. **9.1
(net-positive) is NOT claimed**; it stays gated on held-out proof (fair human
baseline, a private score never selected against, and a sustained multi-step
trend). Specific target instances (a coding model, a signal pipeline, etc.) are
ordinary initiatives and are deliberately **not** part of this seed.

## [3.23.1] — 2026-09-09

### Fixed — BOB_WRITE_EPIC_STORIES JSON generation (structured outputs) + seeded

Bob's story author choked when fed character-dense Rocky research (em dashes, `$14.2B`, `RWD/payer` slashes, nested quotes): the LLM emitted JSON with unescaped inner quotes/newlines and occasional trailing prose, and the proc's prompt-only + greedy `re.search(r'\{.*\}')` + `json.loads` path failed with *"Extra data at column 443"* and *"Expecting ',' delimiter at column 2746"*. Because the parse feeds artifact creation with no fallback, this was a **hard failure** (no epic/stories written) — worse than the other LLM→JSON sites, which degrade gracefully.

- **Root fix — Cortex structured outputs.** The LLM call now uses `SNOWFLAKE.CORTEX.COMPLETE(model, messages, {response_format:{type:json, schema:…}})`, so the model output is **platform-guaranteed schema-valid** and the escaping failure class is eliminated at the source. Reads the schema-conforming object at `env:structured_output[0]:raw_message`.
- **Fallback hardened.** If structured output is unavailable, falls back to an unconstrained completion + a **balanced-brace extractor** (respects JSON strings/escapes) instead of the greedy `\{.*\}` that swallowed trailing braces.
- **Tags de-hardcoded.** Dropped the baked-in `nextgen`/`coding-llm` epic tags and `NextGen Coding LLM MVP` default title; tags now derive from the product argument.
- **Now in the seed.** The proc was **live-only** (created ad-hoc 2026-09-02, absent from every seed) and would have vanished on a fresh install / re-seed. Added to `seeds/engine/03_procs.sql` with `GRANT USAGE` to `GUPPIWHEEL_ADMIN` + `GUPPIWHEEL_CONTRIBUTOR`.
- **Proven** on `RES-130-ROCKY` (the exact failing input): `parse_path=structured`, `note=null`, 5 stories written with real bodies.

### Audited — sibling LLM→JSON generators (no change this release)

Reviewed the other agents' JSON-from-LLM paths. All degrade gracefully (raw-text fallback, empty-array + retry, or validate+repair), so none hard-fail like the above — but they share the fragility class and are candidates for the same structured-output upgrade: `ROCKY_EXECUTE` swarm reconciler, `ROCKY_AB` judge, `RADAR_ASSESS` (can silently under-assess a batch), `BOB_EXECUTE` claim-localization. `BOB_EXECUTE`'s main author already has fence-stripping + `strict=False` + a validate→repair loop.

## [3.23.0] — 2026-09-04

### Added — GUPPI_LIB widget library ships with the plugin (reverses 3.22.0 type-only)

3.22.0 shipped the WIDGET **type** only ("no GUPPI_LIB scaffold, no bundled code"). 3.23.0 **consciously reverses that for the library**: the plugin now carries and installs the canonical `GUPPI_LIB` widget-library impls, so a fresh install has a populated, governed library instead of an empty pointer target. The **repo becomes the source of truth**; a live `GUPPI_LIB.LIB` is a deployment of it.

- **`seeds/library/01_widget_library.sql`** (grant-once / account phase, ACCOUNTADMIN, idempotent): creates the least-privilege **`GUPPI_LIB_STEWARD`** role (owns the `LIB` schema + `WIDGET_FILES` stage + `PARSE_DICOM`), the `GUPPI_LIB` db (owner ACCOUNTADMIN), and the named-family grants (VIEWER read incl. stage READ; CONTRIBUTOR/ADMIN execute + FUTURE funcs/procs). Explicitly revokes PUBLIC (current + future) — clears a residual future-USAGE→PUBLIC left from pre-standardization.
- **`assets/widgets/*.sql`** (7 build templates: storage-index, semantic-index, search-index, agent, governance, spcs-head, verify-build) — reference-free, generalized from the proven imaging `DICOM_BUILD_*` recipes — plus a documented file-PUT install step (`assets/widgets/README.md`) to load them into `@GUPPI_LIB.LIB.WIDGET_FILES`.
- **`seeds/content/widget_catalog.sql`** — idempotent `SEED_WIDGET_CATALOG()` that mints the `W-1..W-10` WIDGET artifacts pointing at the impls (object FQN for `W-1` PARSE_DICOM; `stage_file` for `W-4..W-10`); skips widgets already present.
- **Platform-DB access convention** (least-privilege: dedicated steward owns, named Guppi family consumes) is now the shipped default for `GUPPI_LIB`, mirroring the live standardization. Stewart's weekly watchdog (`STEWART_AUDIT`/`STEWART_TASK`) validates it.

### Fixed — engine version-stamp drift

`seeds/engine/03_procs.sql` `PUBLISH_PLUGIN_VERSION` had lagged at `3.21.1` through the 3.22.0 release; now `3.23.0`, restoring the SDLC 13.1 four-way match (plugin.json == stamp == README == live).

### Out of scope (separate pass)

The RSI engine, experience-card memory, Bob's RSI versions, and the Stewart watchdog remain live-account only — deliberately **not** packaged here (the RSI loop rides the PrPr Cortex Workflow Automation, which should not be a hard plugin dependency until GA).

## [3.22.0] — 2026-08-31


### Added — WIDGET artifact type (governed pointer to a reusable building block)

A new first-class artifact TYPE, **WIDGET**: a governed catalog entry that POINTS to a reusable building block (proc/UDF/HTML pattern/python/…) living anywhere in the account. The artifact carries metadata only; the implementation lives at `content.pointer.ref` (default library home `GUPPI_LIB.LIB`) and is **referenced, never copied**.

- **Scope is type-only.** No widget *implementations* ship in this plugin — no `GUPPI_LIB` scaffold, no bundled code. The type is documented and made mintable; impls are provisioned in the account and referenced.
- **Single-source rule.** One physical impl + one WIDGET artifact. A widget surfaces in many contexts via **tags + the pointer**, never as a copy — e.g. `W-1` (PARSE_DICOM) is tagged `imaging-dicom` **and** `guppi-showcase`, appearing in the imaging catalog and the platform showcase from one row over one impl (`GUPPI_LIB.LIB.PARSE_DICOM`). Domain packs declare a dependency and reference the pointer; the library steward (core guppi) maintains the canonical impl.
- **Seed parity.** `TYPE_REGISTRY` gains the WIDGET row (global `W-` series, stages `Draft → Published → Deprecated`, `ID_SERIES_ENTITY=WIDGET`); `bootstrap.sql` seeds the `WIDGET` id-allocator entity; the semantic view's canonical-type enumeration moves 14 → 15. Existing installs pick up the allocator row via `seeds/upgrades/3.21.1-to-3.22.0.sql` (insert-if-missing; will not reset an advanced counter).
- **Skill docs.** `skills/guppiwheel/SKILL.md` documents the type, its create-path (`CREATE_ARTIFACT('WIDGET', …)`), the per-type stages, the content contract, and the single-source rule.

### Changed — TARS agent routes live-account audits to the server-side agent

`agents/tars.md` now instructs: for any audit touching the live Snowflake account, call the server-side `GUPPIWHEEL.PUBLIC.TARS_EXECUTE(...)` agent, whose read-only / independent-model / deterministic-aggregate / narrow-write guarantees are enforced **structurally** in Snowflake objects (owned by the powerless `TARS_AUDITOR`/`TARS_WRITER` roles) rather than by advisory prose. The CoCo subagent is retained only for repo/file audits where there is no account data to protect. Traces to INIT-88 (Guppi RSI).

## [3.21.1] — 2026-08-18


### Fix — SDLC preflight sweep: five genuine drift items

Ran the full 16-check preflight rather than spot-checking. Every failure below was real.

- **Check 13.3 — rules drift.** `TMG-003` (violation open >14 days without acknowledgment) existed **live** and in `seeds/_legacy_v2/` but was missing from `seeds/engine/02_rules.sql`, so a fresh install silently lacked it. Promoted back into the engine seed.
- **Check 13.5/13.7 — RULE-018 violations.** Three artifacts used **local file paths** as launch targets, resolving on exactly one laptop. One of them (a customer-facing rendering) was repaired the governed way: bytes staged to `@ARTIFACT_ASSETS`, republished as a new APP, original superseded via `MERGE_ARTIFACTS` (supersede-don't-destroy); launch now returns a real presigned URL. `snowcycle-app-003/004` still point into another user's home directory — the bytes are unreachable, so these need their author.
- **Check 15 — plan-to-wheel.** Both recent plans were orphans on disk. Published as `NAR-99` (desktop-to-wheel capture, INIT-78) and `NAR-98` (Bond/ArcticMem, INIT-110). The first is this release's own architecture plan — a RULE-013 miss by the agent that built the RULE-013 enforcement.
- **Check 11 — skill registry.** 86 local skills vs 78 registry rows. The sync script *also* broke under the new RBAC posture: it writes with the connection's default role, now `GUPPIWHEEL_CONTRIBUTOR`, which lacked INSERT on `SKILL_REGISTRY.PUBLIC.SKILLS`. Granted there — a separate database from the wheel substrate, so no wheel write path is reopened — then synced (15 inserted, 65 updated, 93 rows). Documented the grant prerequisite and the script's real path (under `plugins/`, not `skills/`).
- **Check 12 — Bond.** No entries despite substantive decisions. Wrote two: govern-by-grant-not-role-introspection, and the sandbox WebGL two-variant rule.

**`NARRATIVE_TEMPLATE_ADOPTION_V` over-flagged its own author.** Publishing the two plan narratives made the new 8th check FAIL. Launch-pointer narratives render from a **staged asset**, so template sections do not apply — that is `CREATE_ARTIFACT`'s documented behavior, not a violation. Added a deliberately narrow `LAUNCH-POINTER` cohort requiring `metadata.launch.stage_path`, so the bytes must actually live in the wheel to qualify. `NEW` still gates and still means the genuinely broken case: **no template AND no staged render** — no defined structure and nothing shareable. Conformance back to 8/8 with zero `NEW`.


### Security/Confidentiality — customer names out of source (the tripwire published its own watchlist)

`PRODUCT_SHARE_LEAK_V` matched customer names via a **hardcoded `RLIKE` literal in the view body**. So the share-leak tripwire published the very customer list it existed to protect — tolerable while this repo was private, a real problem now that it is public.

- **New `CUSTOMER_SUBJECT_TERMS` table** (governance-as-data), **seeded EMPTY** — each install populates its own terms; no customer names ship in this repo. `PRODUCT_ID` is nullable because a prospect may have no product row yet. Contributor-curatable, like `PRODUCTS`.
- **`PRODUCT_SHARE_LEAK_V` rewritten** to `EXISTS` against that table. Verified **exactly equivalent** on the origin account before/after: 41 artifacts matched by both, 0 missed, 0 extra. Detection is unchanged; only the names moved.
- **Side benefit:** onboarding a customer to the watchlist is now an INSERT, not a code change and reseed.
- **Caveat, stated plainly:** with an empty table the row-level half matches nothing, so `no-share-leak` passes trivially on a fresh install. Populate the table before relying on the check.
- Also genericized the two remaining name references in live source (a `TYPE_REGISTRY` ID-prefix example and a `BOB_EXECUTE` usage example). Historical CHANGELOG entries below still name accounts; git history retains them regardless, so removing those would require a history rewrite — not done here.

## [3.21.0] — 2026-08-18

### Feature/Fix — Governed repair doors + drift control: close the reasons to hand-write DML

An account-level forensic audit found **five** conformance failures. Every one traced to an **ungoverned write**, not an engine bug — so this release removes the reasons anyone reaches for raw DML, and makes a recurrence visible. The account that prompted this went from 3/8 to **8/8 PASS**.

What the audit actually found, and what each fix addresses:

| Symptom | Root cause | Fix |
|---|---|---|
| duplicate `NAR-39`, 3 unhashed rows | raw `INSERT INTO ARTIFACTS` — no collision check, no birth hash | `DIRECT_DML_TRIPWIRE_V` (detect) + CONTRIBUTOR posture (prevent) |
| invalid stage `Narrated` | direct write bypassed `ADVANCE_STAGE`, so the stage rules engine never bound | same |
| ID counter moved **backward** 55, re-issuing live IDs | hardcoded `UPDATE ID_CONVENTIONS SET NEXT_SEQ = 40` | `RESYNC_ID_SERIES` (forward-only) |
| customer-subject research on the shared `guppi` boundary | no governed way to change `PRODUCT_ID` | `RETAG_PRODUCT` |
| narratives render inconsistently when shared | `NARRATIVE_CONFORMANCE_V` structurally **cannot see** untemplated narratives | `NARRATIVE_TEMPLATE_ADOPTION_V` + 8th gate check |

- **`RETAG_PRODUCT(id, product, reason)`** — governed change of `ARTIFACTS.PRODUCT_ID`, the last field that still forced raw DML (`UPDATE_OWN_ARTIFACT` covers only TITLE/CONTENT/TAGS). Validates the target against `PRODUCTS` and returns the allowed list on a miss (no free-text tags), normalizes to registered casing, allows explicit clearing to NULL, refuses no-ops, requires a reason, logs before/after to `VIOLATIONS` under RULE-021. **Refuses duplicate-ID rows** — an `UPDATE … WHERE ID = ?` would hit both halves of a duplicate pair and corrupt the good one (the same hazard `BACKFILL_UNHASHED` carries). `PRODUCT_ID` is not in the birth-hash bundle, so re-tagging **preserves `ROW_HASH`**.
- **`RESYNC_ID_SERIES(entity, reason)`** — forward-only counter repair; recomputes `NEXT_SEQ` from the data and **refuses to move backward**, the property the manual UPDATE lacked. Matches strictly `PREFIX + digits`, so date/slug-suffixed IDs (`NAR-RADAR-20260702`) and suffix-tagged IDs (`RES-111-ROCKY`) are excluded. *(An earlier cut used `REGEXP_SUBSTR(ID,'[0-9]+$')` and set a counter to 20260703 — `REGEXP_LIKE` is a **full-string** match in Snowflake.)*
- **`DIRECT_DML_TRIPWIRE_V`** — detective control for RULE-028/029. The discriminator that makes it usable: procedures run `EXECUTE AS OWNER`, so proc-internal SQL is indistinguishable from hand-written DML **by role alone** — a naive version flags every governed write. Client-issued statements carry a `QUERY_TAG` (`app=cortex_code_desktop`, `query_source=agent_tool`); proc-internal statements carry **none**. Tagged = someone typed it. This cut false positives to zero. ACCOUNT_USAGE lag is 45min-3h, so it is forensics — **prevention is running as `GUPPIWHEEL_CONTRIBUTOR`** (RULE-034).
- **`NARRATIVE_TEMPLATE_ADOPTION_V` + `narrative-template-adoption`** (8th conformance check). `NARRATIVE_CONFORMANCE_V` only inspects narratives where `CONTENT:template IS NOT NULL`, so untemplated ones were invisible: the gate read PASS while most live narratives had no guaranteed sections, order, or headings. That is the structural inconsistency people hit **when they go to share**. Cohorts: `LEGACY` (pre-cutoff), `MIGRATED` (`metadata.migrated_from` — legacy content re-created through the chokepoint; templating it would rewrite the original author's work), `NEW`. Only `NEW` gates.
- **Both procs are ADMIN-gated *by grant*, not by an in-proc role check.** Inside `EXECUTE AS OWNER`, `CURRENT_USER()` is the caller but `CURRENT_ROLE()` is the **owner's** role, so role introspection in the body is unreliable. An ownership check would also fail in practice: agent-authored artifacts (Rocky) are owned by the agent, so the human curating them is never the owner.
- **`hooks/lifecycle.sh` — artifact-before-deliverable (RULE-013) enforced at the write path.** Hybrid gate: **blocks** creating a new deliverable with no active initiative, **warns** on edits to an existing one, and records `pending_captures[]`. Deliverable detection is **extension-driven** (`.html/.pdf/.ipynb/.pptx/.docx/.plan.md`), not directory-driven — an earlier cut keyed off `~/Downloads/*` and blocked ordinary `.py` scratch files. Scratch paths (playground, `/tmp`, `.git`, `node_modules`) are exempt. Fails **open** on internal error (`set -uo pipefail`, no `-e`): a broken hook must never wedge the IDE.
- **`skills/wheel` — new `capture` verb.** Documents the full desktop→wheel path: resolve initiative → **sandbox lint** → PUT → `PUBLISH_ARTIFACT` → provenance → supersede-on-recapture → `GET_ARTIFACT_LAUNCH` parity check → clear debt. Adds the NARRATIVE-vs-APP class split (a hand-built deck is an APP; mislabeling it a NARRATIVE guarantees it won't match the canonical render) and corrects the canonical state-file path.
- **Sandbox lint before capture.** A deck that renders locally can still break when shared: the Snowflake report sandbox blocks remote/sibling `<script src>`, inline handlers, `eval`, and runtime network calls. Three.js is **vendored** at `/libs/three@0.169.0/three.module.min.js` as an ES module — but ES module imports are CORS-blocked over `file://`, so a WebGL deck genuinely needs **two variants**: `/libs/` for the shareable wheel copy, sibling UMD for local presenting. Keep them in sync.
- **`seeds/upgrades/3.20.1-to-3.21.0.sql`** — additive migration (RULE-019) with a five-part post-upgrade audit, including a **latent counter drift** query that finds every series where `NEXT_SEQ` has fallen at or below the max live ID and will re-issue on next allocation. On the origin account that query surfaced **6** additional desynced series beyond the known one.

## [3.20.1] — 2026-08-03

### Fix/UX — Outcomes tab: collapsible rows + contextual per-metric charts

The Outcomes tab rendered every outcome as a full, always-expanded card (stacked/squeezed), and fed *every* real outcome the same account-wide "artifacts created / week" bar chart — so value outcomes like OUT-3/OUT-4 showed an identical, context-free chart.

- **Collapsible list** — outcomes are now AILC-style click-to-expand rows (`.oc-row`, mirrors the `.prod` twisty toggle); detail builds lazily on first open. Collapsed row shows a headline signal (wheel: spins/28d; value: metrics-tracked count).
- **Contextual charts** — value outcomes render per-metric **baseline → now → target** trajectories (`metricTrajectory`, direction-aware so "trending to zero" targets fill correctly) instead of the global bar chart. Outcomes with no metrics show an honest empty-state (no filler chart). The wheel outcome keeps its spin trio + gears + the throughput chart, now relabeled "Wheel throughput — account-wide".
- **Scorecard fix** — `outcomes_scorecard()` previously emitted metrics only for outcomes with a `metric_app`, silently dropping `CONTENT.metrics`. It now falls back to the outcome's own declared metrics, so value outcomes (e.g. OUT-4, 6 baseline/target metrics, no app) render their trajectories.

## [3.20.0] — 2026-08-03

### Feature — E-014 Narrative templating: one content structure, enforced at the write-path (no drift)

Every narrative is now authored to a **governed template**, enforced where it is written — not by prompting. Legacy narratives are grandfathered (go-forward only).

- **`NARRATIVE_TEMPLATE` (governance-as-data).** New table: one row per (template, section) with ORD, REQUIRED, HEADING, KIND, HINT, TEMPLATE_VERSION. Four starter templates seeded: `default` (6 sections), `account_brief` (6), `internal_plan` (5), `position` (4). Changing the structure = editing rows, never code/prompt.
- **`VALIDATE_NARRATIVE_CONTENT` + `CREATE_ARTIFACT` gate.** A session-backed validator reads the template, **hard-rejects** a missing required section or an unknown section, composes a canonical `body_md` in ORD order (headings from the template), and stamps `template` + `template_version`. `CREATE_ARTIFACT`'s NARRATIVE branch enforces it whenever content declares a template; templateless/launch-pointer narratives keep the legacy `body_md` path.
- **`CREATE_NARRATIVE` / `UPDATE_NARRATIVE` paved road.** Section-keyed authoring doors that delegate to the single write path (RULE-029), so every narrative born through them is template-conformant.
- **Template-driven renderer.** `ENSURE_NARRATIVE_HTML` renders section-by-section from `NARRATIVE_TEMPLATE` (markdown tables/lists supported), legacy `body_md` fallback.
- **Bob is THE narrative writer (refactor).** `BOB_EXECUTE` generates its rubric from the template, emits **section-keyed** output, selects writers via `MODEL_CATALOG.ROLE` — default a single **Sonnet-class** writer (not Opus), opt-in `P_BAKEOFF` for the full multi-model bake-off — cross-judges with independent models (RULE-023), runs **conform-or-repair** against the gate, and writes the winner via `CREATE_NARRATIVE`. New 5-arg signature `(P_RESEARCH_ID, P_TARGET, P_ANGLE, P_TEMPLATE, P_BAKEOFF)` plus a 3-arg stub (auto-template, single-writer) for CoWork/legacy.
- **`MODEL_CATALOG.ROLE`** set: `claude-sonnet-4-5` + `openai-gpt-4.1` = `both` (writer-eligible + judge), `llama3.3-70b` + `mistral-large2` = `judge`.
- **`NARRATIVE_CONFORMANCE_V` tripwire**, wired into `GUPPI_CONFORMANCE_V` as `narrative-conformance` (PASS). Lists only template-stamped narratives that violate their template; legacy unstamped narratives are exempt.
- **Bob callable from CoWork.** New `build_narrative` generic tool on `GUPPIWHEEL_COWORK_AGENT` wired to `BOB_EXECUTE`, with Building-stage dispatch instructions.

## [3.19.3] — 2026-07-21

### Fix — Canonicalize the agent name to "Stewart" (kill the Steward/Stewart drift)

The propose-only grounding agent has one name — **Stewart** — but the homophone role-word *steward* had crept into prose and, notably, the live agent's own persona line ("You are Stewart — the Steward of…"). Machine-facing surfaces were already correct (`STEWART_AGENT`, `STEWART_AUDIT`, `STO-STEWART-`), so this pass only touches human-readable text.

- **Prose reworded** across `README.md`, `CHANGELOG.md`, `agents/steward.md`, and the `05_agents.sql` comments/persona: the role-word *steward* is replaced with a plain synonym (*custodian* / *sub-agent*), keeping **Stewart** strictly as the proper name so nothing reads as "Stewart the Stewart."
- **`STEWART_AGENT` recreated live** from the canonical seed spec. The live agent had drifted to an older, terser instruction set (deployed 2026-06-17, never refreshed) and still said "the Steward"; the redeploy fixes the name and restores the fuller seed instructions in one step.
- **Deliberately left as-is** (identifiers, not prose): the `agents/steward.md` filename (rename needs the org-blocked `mv`), the `name: steward` subagent id, and the `steward_audit` tool alias. Renaming those would touch invocation surfaces for no functional gain.

## [3.19.2] — 2026-07-21

### Fix — Seed hygiene (PLAT-D008), lowercase-`bob` retirement, RULE-033 message sync

Three drift closures, no engine behavior change:

- **PLAT-D008a** — `RESOLVE_APP_METRIC` (the viewer's launch-time app-KPI resolver, created live 2026-07-08) was an orphan: live but never in the seed, so a fresh install / re-seed would lack it. Captured its DDL into `03_procs.sql` with `VIEWER`/`CONTRIBUTOR`/`ADMIN` grants.
- **PLAT-D008b** — the seed's `PUBLISH_ARTIFACT` contributor grant named the 4th arg as `VARIANT`, but the live proc's `P_LAUNCH_SPEC` is `VARCHAR` (scalar JSON surface). The signature mismatch made the `GRANT` a silent no-op. Corrected the grant to the all-`VARCHAR` (7-arg) signature and granted live.
- **Retire the lowercase `bob` subagent** — `agents/bob.md` is now a deprecation stub. The Task subagent freelanced (web/Workspace tools, no wheel SQL) and drifted (invented artifact ids/types/`CREATE_ARTIFACT` params). The real Bob is the server-side `BOB_EXECUTE` procedure; the stub redirects there. Architecture doc now lives in the `BOB_EXECUTE` header.
- **RULE-033 message sync** — the live `RULES.MESSAGE` for RULE-033 predated the `NORMALIZE_ARTIFACT_CONTENT` guarantee (shipped in 3.19.0). Reconciled live rules to the seed so the doctrine text matches the shipped mechanism.

## [3.19.1] — 2026-07-21

### Fix — Cleaner narrative composition: body-alias leads unlabeled

`NORMALIZE_ARTIFACT_CONTENT`'s compose branch now promotes a single body alias (`markdown`/`body`/`description`/…) as the **unlabeled lead** and appends only the non-alias keys as `## Section` blocks — so prose leads clean instead of being buried under a `## Markdown` heading. Purely structured docs (no alias) compose all keys as sections, unchanged. Re-derived the previously-normalized narratives from their preserved originals.

## [3.19.0] — 2026-07-21

### Add — One canonical narrative shape: NORMALIZE_ARTIFACT_CONTENT at every write path

Narrative `CONTENT` had drifted across 5+ shapes (only 4 of ~83 used the canonical `body_md`) because `CREATE_ARTIFACT` stored structured objects as-is and `UPDATE_OWN_ARTIFACT` normalized nothing — so the viewer's Open rendered raw JSON / incomplete data.

- **New `NORMALIZE_ARTIFACT_CONTENT(VARIANT, VARCHAR)` UDF** — one pure, shared normalizer. For renderable types (`NARRATIVE`) it guarantees `CONTENT.body_md`: promotes a single body alias, else losslessly composes every key into `## Section` blocks. NULL-in → NULL-out.
- **Wired into BOTH write paths** (`CREATE_ARTIFACT` + `UPDATE_OWN_ARTIFACT`) so narratives are born canonical for every producer.
- **`ENSURE_NARRATIVE_HTML` trusts `body_md`** (defensive on-the-fly compose via the same UDF; no more raw JSON dump).
- **Producer tidy**: `BOB_EXECUTE` + `RADAR` write `body_md` directly.
- **RULE-033** ratified: `body_md` guaranteed at all write paths.
- Backfill of existing narratives + stale-render invalidation ships as a follow-on data pass (same UDF).

## [3.18.1] — 2026-07-21

### Fix — Bob unblocked (malformed model config) + audience-conditional rubric

Bob could not run in-region: `agents/bob.md` declared `model: per-candidate ... judges cross-score`, which the CoCo Task runtime reads as the subagent's own model selection and rejects ("switch to auto"). Separately, `BOB_EXECUTE`'s rubric unconditionally scrubbed the word "Guppi" and framed every output as a customer Snowflake pitch — so Bob could not author internal Guppi deliverables (e.g. a build plan under an E-27 initiative).

- **`agents/bob.md`**: `model:` → `auto`. The cross-judge lives inside `BOB_EXECUTE`, not the agent's model field; RULE-023 is unchanged.
- **`BOB_EXECUTE` rubric is now audience-conditional**: internal / for-Guppi work (parent `PRODUCT_ID='guppi'`, or an explicit "internal"/"for guppi" angle cue) authors per the ANGLE and names Guppi freely (a phased plan when asked); customer / external keeps the unchanged positioning-narrative rubric **with** the Guppi scrub. The NARRATIVE title and `no_guppi_mention` flag follow the same branch.
- No change to the bake-off / cross-judge (RULE-023) or to grants.

## [3.18.0] — 2026-07-21

### Add — Orchestrator role ladder: GUPPI_BUILDER tier + RULE-034 (least-privilege posture)

CoCo is meant to operate as an orchestrator (least-privilege), routing every wheel change through the governed procs — but nothing shipped a builder tier for MVP work, and the guppiwheel skill still told contributors they could "insert/update artifacts" directly (contradicting the RULE-028 lockdown).

- **New `GUPPI_BUILDER` role** (`seeds/engine/01_schema.sql`), between CONTRIBUTOR and ADMIN: inherits `GUPPIWHEEL_CONTRIBUTOR` and adds `CREATE DATABASE/WAREHOUSE/COMPUTE POOL/APPLICATION/APPLICATION PACKAGE` + `BIND SERVICE ENDPOINT` + `CORTEX_USER` for building MVPs — with **no** direct `ARTIFACTS`/`RULES` DML, so elevating to build never reopens the wheel-write hole.
- **New RULE-034 (warn)** — "IDE Session Agent Operates as Orchestrator (Least-Privilege by Default)." Documents the posture AND the critical mechanic that `USE ROLE` alone does not constrain an admin-holder (sessions default to `SECONDARY ROLES = ALL`); genuine least-privilege needs `USE SECONDARY ROLES NONE` or `DEFAULT_SECONDARY_ROLES=()`. Seeded and applied live.
- **Fixed stale RBAC doc** in `skills/guppiwheel/SKILL.md` (contributors are procedure-mediated, not direct-DML) and added an Operating Posture section.
- Per-user `DEFAULT_ROLE`/`DEFAULT_SECONDARY_ROLES` posture and granting the builder to humans are **account** operations (not seeded), by design.

## [3.17.3] — 2026-07-17

### Fix — CREATE_ARTIFACT silently dropped prose bodies to `{}` (objective-side hardening)

`CREATE_ARTIFACT` (the single gated write path, RULE-029) parsed `P_CONTENT` with `json.loads` and, on failure, **silently** fell back to `{}` — so any non-JSON body vanished with no error, no warning, and a green chain. Discovered when 14 artifacts captured in one session (`RES-9/13/14/15/16`, `PLAT-D5`, `TRE-1..8`) all read back as `{}`. Storage was never the problem (`CONTENT` is a 16 MB VARIANT); the proc was the problem.

- **Smart content routing** in `CREATE_ARTIFACT` — routes `P_CONTENT` by first non-whitespace char: a JSON object/array is stored structured as-is; plain text/markdown is auto-wrapped into `{"body_md": "<text>"}` (prose is never lost); input that **looks** like JSON (`{`/`[`) but fails to parse returns a loud `{"error":"P_CONTENT is not valid JSON"}` and inserts nothing. `P_METADATA` is structured-only with the same loud-error behavior.
- **`body_md` is now the first-class long-form key** — the NARRATIVE doc renderer prefers `CONTENT.body_md`; all typed-key views, dedup, and the birth-hash bundle are unaffected (additive key, no schema change).
- **New `GET_ARTIFACT_BODY(id, offset, len)`** (read-only, VIEWER) — pages large bodies past a SQL client's cell-render cap (display-only, not storage).
- **New RULE-033 (block)** — "Artifact Bodies Are JSON; Long-Form Prose Lives in CONTENT.body_md." Seeded (`seeds/engine/02_rules.sql`) and applied live.
- Docs: `skills/guppiwheel/SKILL.md` gains a content-shape section; no backfill needed (existing bodies use valid JSON; `body_md` is additive).

## [3.17.2] — 2026-07-16

### Fix — Rocky invocation routes to the local subagent footgun (PLAT-D5 / INIT-75)

"Run Rocky" resolved to a **local `rocky` task-tool subagent** instead of the server-side agent. Because `agents/rocky.md` exists, CoCo Desktop exposes a local `rocky` subagent_type; spawning it runs unscoped foreground web research with a ~25-min background-agent cap, so it **times out and writes nothing**. CoCo then freelanced the RESEARCH as itself. Observed in CHRISSY's INIT-92 Pass 2: the local run was cancelled at the wall-clock limit, then `RES-11` was hand-authored (OWNER=CHRISSY, stuck at `Initiate`) — violating Rocky's SYSTEM / `RES-{N}-ROCKY` / Built attribution. Root cause is **invocation routing**, not infrastructure: `ROCKY_TASK` was healthy (every 5 min, all SUCCEEDED) the entire time.

- **New RULE-032 (block)** — "Rocky Runs Server-Side; Never Spawn a Local Rocky." Running Rocky = one `SUBMIT_INITIATIVE(...)` call; a locally-invoked rocky agent may ONLY enqueue and stop; NO-FREELANCE on miss/timeout (re-enqueue, never hand-author the RESEARCH); a Pass-2 on an already-`Built` initiative is a fresh `SUBMIT_INITIATIVE`. Seeded (`seeds/engine/02_rules.sql`) and applied live.
- **`agents/rocky.md`** — adds an "INVOCATION CONTRACT" section up top (server-side only, no local research, no freelance, Pass-2 = fresh submit).
- **`skills/guppiwheel/SKILL.md`** — guardrail note on the `SUBMIT_INITIATIVE` decision-tree row.
- Filed and tracked as **PLAT-D5** under INIT-75; cleanup superseded `RES-11` and re-queued the INIT-92 Pass 2 on the governed path.

## [3.17.1] — 2026-07-16

### Fix — CREATE_ARTIFACT per-type stage validation (PLAT-D4 / INIT-75)

`CREATE_ARTIFACT` validated `P_STAGE` against the **union of every type's stages** and defaulted to `'Initiate'` — so an artifact whose lifecycle doesn't include `Initiate` could be born at an invalid stage without error. This bit OUTCOME (`ASPIRATIONAL → SELECTED → TRACKED → RESOLVED`) and DEFECT (`Research → …`): a no-stage create landed at `Initiate`, a stage neither type owns. Surfaced when a `GUPPIWHEEL_CONTRIBUTOR` tried to create an OUTCOME — their agent had raw-`INSERT`ed (correctly blocked by RULE-028) instead of calling the proc, masking the real per-type-stage gap.

- **Per-type stage now.** The proc reads the type's ordered `TYPE_REGISTRY.STAGES`, **defaults `P_STAGE` to that type's first stage** (OUTCOME → `ASPIRATIONAL`, DEFECT → `Research`, standard types → `Initiate`), and **rejects any stage not in that type's own lifecycle** (`invalid STAGE for type`). No behavior change for callers already passing a type-valid stage; every internal delegating proc does.
- **Stale raw-INSERT guidance purged** from our own docs an agent could imitate: `agents/tars.md` and `skills/guppi/SKILL.md` now show `CALL CREATE_ARTIFACT('AUDIT', …)`; `skills/guppiwheel/SKILL.md` gains an explicit OUTCOME example + per-type stage note.
- Filed and tracked as **PLAT-D4** under INIT-75 (dogfooded: the defect itself was created at `Research`, since omitting the stage would have hit the very bug).

## [3.17.0] — 2026-07-15

### Feature — "The Wheel" viewer tab: the two core principles on one page (PLAT-33 / E-27 / INIT-88)

New global tab in the Guppi viewer that presents Guppi's two core principles side by side: the animated **GuppiWheel** (the engine — 5 stages orbiting an OUTCOME hub) and the **9-level CoCo Maturity Model** (how far the practice has climbed), meeting at **Level 9, Recursion**. Grounds the "GuppiWheel is our testbed for RSI" thesis (Weco AIDE2 ladder: 9.0 delegation → 9.1 net-positive → 9.2 ignition → 9.3 inflection) in a visible artifact.

- **`templates/index.html`** — adds the `data-view="wheel"` global tab button + `#view-wheel` section.
- **`static/guppi.js`** — `renderWheel()` builds the responsive layout (wheel canvas + 9-level model + apex sublevels) from `LEVELS`/`RSI_SUB` consts; ported canvas animation (`setupWheelCanvas`/`startWheel`/`_wcDraw`) from guppi-story-v3; `switchView` starts the animation on enter, stops it on leave.
- **`static/guppi.css`** — "The Wheel" styles; sticky wheel column scoped to wide screens (`min-width:901px`) so the stacked narrow view doesn't overlap.

Local viewer feature only — no seed/schema/proc changes. Chain unaffected (`VERIFY_CHAIN` ok, `unhashed_rows` 0 after an unrelated backfill of one legacy raw-inserted AUDIT row).

## [3.16.3] — 2026-07-15

### Hardening — No unilateral duplicate-override (PLAT-31 / INIT-75)

Follow-on to PLAT-28's dup gate. The gate HOLDed correctly, but an IDE session agent force-bypassed it (`P_FORCE=TRUE`) and spawned a duplicate initiative (INIT-84) against an explicit "use the existing INIT-79" instruction. Reconciled via `MERGE_ARTIFACTS`. Root cause: the Cowork agent's `submit_initiative` tool omits `P_FORCE` (it cannot force) — the force came from a raw 4-arg SQL call; and this account connects as ACCOUNTADMIN, so grant revokes don't fully bind. Behavioral control (skill + rule) is therefore primary; proc/grant hardening is defense-in-depth + auditability.

- **`SUBMIT_INITIATIVE` — reason-required force.** New 5-arg core (`…, P_FORCE, P_FORCE_REASON`): forcing past a dup HOLD now REQUIRES a non-empty reason, stamped to `metadata.dup_override = {reason, forced}`. 4-arg becomes a thin wrapper (delegates with no reason → core rejects a reasonless force). 3-arg dup-gated path unchanged. Verified: force with empty reason → `ERROR`, zero artifacts created.
- **Force is ADMIN-only.** The 4-arg + 5-arg overloads are granted to `GUPPIWHEEL_ADMIN`; the 3-arg (dup-gated) stays `GUPPIWHEEL_CONTRIBUTOR`. The 3-arg delegates via `EXECUTE AS OWNER`, so contributors still submit on the gated path.
- **RULE-031 "No Unilateral Duplicate-Override"** added to `RULES` (block, non-overridable).
- **`guppiwheel` skill** rewritten: proc-mediated create-paths decision tree, VARCHAR-return gotchas (`SUBMIT_INITIATIVE`/`MERGE_ARTIFACTS`), and the never-force dedup rule (replaces stale raw-`INSERT` guidance that violated RULE-029).
- Cowork agent gains a RULE-031 HOLD instruction in the seed (05_agents.sql); live agent unchanged (cosmetic — its tool already cannot force).

## [3.16.2] — 2026-07-13

### Fix — ROCKY_AB narrative-create argument count (07_radar.sql)

`ROCKY_AB`'s comparison-narrative call passed 6 params to `CREATE_ARTIFACT`'s 7 placeholders — it was missing the leading `'NARRATIVE'` P_TYPE (the sibling RESEARCH calls in the same proc pass 7 correctly). The line was non-functional (and, after 3.15.0's TYPE enforcement, would hard-reject). Added the `'NARRATIVE'` type arg so the A/B comparison narrative is created correctly. Verified: the fixed 7-arg call binds (NARRATIVE type + Published stage accepted, reaches the dedup/duplicate path) with zero rows created. Not caused by any prior release — pre-existing bug surfaced during the Narrated→Published work.

## [3.16.1] — 2026-07-13

### Refactor + rename — app-family/id-series to TYPE_REGISTRY; stage Narrated -> Published (INIT-37)

Two bundled changes. (A) Centralize the last hardcoded type-group and the ID-series mapping into TYPE_REGISTRY (behavior-preserving). (B) Rename the terminal lifecycle stage Narrated -> Published to end the NARRATIVE-type vs Narrated-stage naming collision.

- **(A) `TYPE_REGISTRY` gains `IS_APP`, `ID_SERIES_ENTITY`, `ID_PRODUCT_SCOPED`.** `APPS_V`, the `app_count` metric, the `STG-002` rule, and `CREATE_ARTIFACT`'s ID minting now all derive from these columns instead of a repeated `('APP','MODEL','DASHBOARD')` literal / hardcoded `if/elif`. Equivalence verified: APPS_V = 25 = direct count; app_count = 25; entity mapping reproduces exactly (APP/MODEL/DASHBOARD mint under APP-, STORY/DEFECT product-scoped). `APPS_V` relocated after the registry so it can reference it.
- **(B) `Narrated` -> `Published`** across STAGES CSVs, `STG-004` (the human-vote gate; `TO_STAGE` updated so advances still gate), `RULE-014`/`STG-005` text, the semantic view, the viewer (py maps, filter option, CSS class), and living docs. Live migration: 52 artifacts moved Narrated -> Published; 0 stage-transition rows affected. Zero hash impact (STAGE is not in the birth-hash bundle) - VERIFY_CHAIN ok, no rows flagged from the migration. Health drift 0/0.
- Known pre-existing (not from this change): `ROCKY_AB` (07_radar) narrative-create call is missing its `'NARRATIVE'` P_TYPE arg (6 params vs 7 placeholders) - already non-functional at that line; seed carries the stage rename for a future fix. COWORK agent prose (05_agents) updated in seed; live agent unchanged (cosmetic).

## [3.16.0] — 2026-07-13

### Feature — Warn-hard duplicate-initiative gate at submit time (INIT-75 / PLAT-28)

Two near-identical initiatives (INIT-80 + INIT-81) were submitted 90 minutes apart and both got Rocky-researched before anyone noticed. Root cause: `CREATE_ARTIFACT`'s dedup only catches byte-identical resubmits, and the submit-time prior-art search was advisory/non-blocking — it even listed INIT-80 as INIT-81's top prior-art hit and let it through. This closes the gap with a real semantic gate.

- **`SUBMIT_INITIATIVE` now gates on semantic similarity.** Before creating, it computes `AI_SIMILARITY` between the submission and the closest existing live INITIATIVE. At or above **0.80** it returns a HOLD naming the match and does NOT create — the human decides. Threshold calibrated on real data (true dup INIT-80/81 = 0.93; related-but-distinct = 0.52). Fails SAFE: any scoring hiccup falls through to a normal submit.
- **Overridable.** A new 4-arg overload `SUBMIT_INITIATIVE(TITLE, HYPOTHESIS, INSTRUCTIONS, P_FORCE)` bypasses the gate when `P_FORCE => TRUE` (stamped `metadata.dup_override`). The existing 3-arg signature is now a thin wrapper that calls the 4-arg with `FALSE`, so the viewer and the COWORK agent are gated automatically with no caller changes. (Snowflake procs don't support DEFAULT args, hence the explicit overload.)
- Verified live: a near-duplicate of INIT-81 was held at 0.911 through the 3-arg path; `P_FORCE` override created and was then superseded.

## [3.15.0] — 2026-07-13

### Feature — Artifact TYPE_REGISTRY (taxonomy as governance-as-data) (INIT-37)

The artifact-type taxonomy was scattered across five places (GROUNDING_HEALTH_V, the semantic view's TYPE comment + AI hint, CREATE_ARTIFACT's hardcoded set, and ID_CONVENTIONS) and had drifted: the semantic view listed only 11 types, so the Slack rep agent couldn't confirm OUTCOME was a real type and honestly punted. This makes the taxonomy first-class governance-as-data with one source of truth.

- **New `TYPE_REGISTRY` table (`01_schema.sql`)** seeded with all 14 canonical types, each with a definition (PURPOSE), ID_PREFIX (descriptive), LIFECYCLE (standard/workitem/outcome), valid STAGES (CSV), IS_LAUNCHABLE, and INTRODUCED_IN. Governance-as-data like RULES; contributors get no direct DML.
- **`GROUNDING_HEALTH_V` derives from the registry.** `canon_type` = `SELECT TYPE FROM TYPE_REGISTRY`; `canon_stage` = the union of `STAGES`. No more hardcoded VALUES lists to drift.
- **`CREATE_ARTIFACT` hard-enforces against the registry.** An unregistered TYPE is rejected with a clean error (register it first); the hardcoded `VALID_TYPES`/`VALID_STAGES` sets are gone. Adding a type = one INSERT into `TYPE_REGISTRY`.
- **Semantic view joins `TYPE_REGISTRY`** (relationship on TYPE) and exposes PURPOSE/LIFECYCLE/STAGES/IS_LAUNCHABLE as dimensions, so Cortex Analyst / the rep agent can authoritatively answer "what is an OUTCOME" and "which types are launchable." Definitions live only in the registry (never restated in the view), so nothing can drift. TYPE/STAGE comments + AI hint synced to all 14 types + OUTCOME's 4-stage lifecycle.
- **SDLC preflight Check 13.8** asserts every live TYPE is registered and every registry type name + stage appears in the semantic view text — the exact drift that hid OUTCOME now fails the push.

## [3.14.1] — 2026-07-12

### Fix — governed, regression-proof plugin version stamp (resolves 3-way version drift)

The plugin version was tracked in three places that had silently drifted: `plugin.json` (source, 3.14.0), the `01_schema.sql` stamp literal (3.8.1 — *staler than live*, so re-seeding would have **regressed** an install), and the live `PLUGIN_VERSION` table (3.10.1). This makes the version single-source and self-healing.

- **New `PUBLISH_PLUGIN_VERSION` proc (`03_procs.sql`).** The governed, `EXECUTE AS OWNER` stamp path the `02_rules.sql` rule already described. Validates semver and enforces a **monotonicity guard** — refuses a lower version unless `P_FORCE => TRUE` — which is exactly what prevents a stale seed literal from regressing a live install. Direct DML on `PLUGIN_VERSION` stays revoked; this proc is the only writer. `v1` scope is semver + monotonicity; the full manifest-compatibility gate (dropped columns/procs, type narrowings) the rule describes remains a documented future extension.
- **Stamp moved out of `01_schema.sql`.** The raw literal `MERGE` (which held the stale 3.8.1) is removed; the single go-forward stamp is now `CALL PUBLISH_PLUGIN_VERSION('3.14.1', 'seed apply', FALSE)` at the tail of `03_procs.sql` (after the proc is defined). Re-running the engine seed now self-heals the live version instead of regressing it.
- **SDLC preflight three-way guard (`skills/sdlc-preflight/SKILL.md`, Check 13.1).** Asserts `plugin.json` version == the `03_procs.sql` stamp literal == live `PLUGIN_VERSION`. `plugin.json` is the single source of truth; the seed literal is a checked mirror; drift fails preflight before a push.
- Dogfooded the new proc on a real 3.10.1 → 3.14.1 transition.

## [3.14.0] — 2026-07-12

### Feature — Guppi Slack Representative recipe (a *suggestion*, not substrate) + birth-hash attestation model (INIT-77, INIT-75)

Two bodies of work. First, the bi-directional Slack representative — built and proven live on the reference account — is packaged as an **adoptable recipe skill**, deliberately in the capability tier rather than the engine seed. Second, `VERIFY_CHAIN` (INIT-75 Thread A) is upgraded to the attestation model we settled on when governed edits collided with the birth-hash.

- **New skill `guppi-slack-rep` (INIT-77).** A read-only, grounded Cortex Agent that answers Slack @mentions in real time on the owner's behalf, via an SPCS Socket Mode listener. Packaged as a *suggestion* — "one Guppi to another, you could do this" — because most installs won't want it (not every team is on Slack; it needs tokens + SPCS budget). Fully parameterized with `{{TOKENS}}`: `SKILL.md` (when-to-suggest, guardrails, deploy runbook, the SPCS→Agent `Bearer`+`OAUTH` auth gotcha) + `assets/` (Socket Mode `app.py`, Dockerfile, requirements, parameterized rep-agent spec, and groundwork/secrets/service SQL reconstructed from the live deployment). **Explicitly NOT seeded** — no rep agent in `05_agents.sql`.
- **Reusability contract baked in.** The agent OBJECT name is generic (`GUPPI_REP_AGENT`); the owner attribution ("on behalf of <owner>") lives only in the persona config. This recipe exists partly to codify *don't name a shared object after a person*.
- **`VERIFY_CHAIN` v3 (`seeds/engine/03_procs.sql`, INIT-75).** Structural checks (genesis / linkage / fork / reachability — delete/reorder/insert detection) remain the hard pass/fail tamper-evidence gate. Content differences on LIVE rows are now **informational** (`modified_since_birth`), not an auto-fail, because governed in-place edits (`MERGE_ARTIFACTS` re-parent + breadcrumb, `UPDATE_OWN_ARTIFACT`) legitimately change hashed bundle fields; superseded rows skip the content recompute. Syncs the seed to the deployed proc.

## [3.13.0] — 2026-07-03

### Feature — Prior-art search on new initiatives + Guppi viewer rewrite (SDLC + AILC)

Two bodies of work. First, new initiatives now search the accumulated corpus for relevant prior art before Rocky researches them — the backlog never goes to zero, so choosing what to build should be informed by what we already know. Second, the Guppi viewer is rewritten from a 1066-line monolith into a maintainable Flask app with a deep-drill AILC view and a gated add-artifact form.

- **Prior-art search (advisory, non-blocking).** `SUBMIT_INITIATIVE` (`03_procs.sql`) now runs a Cortex Search scan over the corpus and attaches the top hits to `metadata.related_prior_art`. `ROCKY_EXECUTE` injects those hits as grounding so Rocky builds on / cites existing work instead of starting cold. Proven end-to-end on INIT-62 ("auto-evolve our sub-agents"): 7 hits including the CoCoEvolve radar find; Rocky's `RES-62-ROCKY` explicitly cited it.
- **Search services seeded (`07_radar.sql`).** `ARTIFACTS_SEARCH_SVC` (over `ARTIFACTS_SEARCH_V`, artifacts-only, INCREMENTAL, arctic-embed-m-v1.5) and a dedicated `RADAR_SEARCH_SVC` (over `RADAR_SEARCH_V`, RDR- pseudo-rows from `RADAR_ITEMS`). Radar finds are discoverable without being promoted to artifacts. Both were missing from seeds — a fresh install would have broken; now bootstrapped with a warehouse guard.
- **Agent reconciliation (`05_agents.sql`).** Documented that `ROCKY_AGENT` is the current research agent (web_search), `GUPPIWHEEL_COWORK_AGENT` is dispatch, and the precursor `GUPPI.PLATFORM.ROCKY_AGENT` was dropped 2026-06-12. Clears up the naming overlap surfaced during Radar work.
- **Guppi viewer rewrite.** `render_guppi.py` 1066 → ~215 lines: `query_guppi()` kept verbatim, inline HTML template extracted to `templates/index.html` + `static/guppi.{css,js}`. Three views — Command Center, **Classic (SDLC)** (kept deliberately: user stories / defects "before picture"), and **AILC** with drill-down from initiative all the way into story/narrative detail via a half-screen detail drawer. New gated **Add Artifact** form writes through `SUBMIT_INITIATIVE` (INITIATIVE) or `CREATE_ARTIFACT` (else) — the same chokepoint agents use (RULE-029). Product is a dropdown (no ad-hoc product creation); INITIATIVE keeps explicit Hypothesis + Instructions fields mapping to the proc params.
- **Chore.** Untracked a stray committed `.pyc` (already in `.gitignore`).

## [3.10.1] — 2026-06-25

### Chore — scrub personal references from shipped skills

Removed operator-specific paths and connection names so the plugin is clean for any installer:
- `build-protocol`, `snowflake-mcp` — `~/Downloads/CoCoStuff/...` local project paths genericized to `<your-projects-root>/`.
- `guppi/render_guppi.py` and `skill-registry-collaborator/sync_skills.py` — connection resolution no longer falls back to a hardcoded `HealthcareDemos`; uses the named connection if `SNOWFLAKE_CONNECTION_NAME` is set, otherwise the default connection.
- `guppi`, `sdlc-preflight`, `skill-registry-collaborator` — example commands use `YourConnection` instead of `HealthcareDemos`.
- Left intentionally: the two `sdlc-preflight` lines that contain `Downloads/CoCoStuff` as the **scanner search pattern** (the leak-detector that finds exactly this class of issue).

## [3.10.0] — 2026-06-25

### Feature — The Bond is now a real, installable, private-by-default feature

Before this release, seeding guppi-platform created `GUPPIWHEEL.*` but **never created THE_BOND** — yet `03_procs.sql` (Bob grounding) and the `the-bond` skill both read `THE_BOND.PUBLIC.MEMORY_STORE`. A fresh install had no Bond and the headline episodic-memory feature errored out. This release makes the Bond install cleanly, empty, and safe.

- **New engine seed `seeds/engine/06_bond.sql`** — bootstraps `THE_BOND.PUBLIC` (MEMORY_STORE, MEMORY_DOCUMENTS, MEMORY_STREAM, MEMORY_SEARCH, BOND_ACCESS_POLICY) idempotently. Ships **empty** (no moments — each instance accretes its own, Bobiverse-style) and **private by default**: `VISIBILITY` defaults to `private` and the row access policy gates every row to admins / owner / rows marked `shared`. Cortex Search binds to the installer's active warehouse (no dictated compute). Wired into the README install order + `guppiwheel-bootstrap`.
- **`the-bond` skill scrubbed + realigned.** Removed the hardcoded personal path + `HealthcareDemos` connection from session-start; it now pulls context with pure SQL on the active connection. Rewrote "Versioning" to the append-only doctrine (moments are immutable; `SUPERSEDED_BY` only for genuine errors, never world-change). Replaced "Cross-Agent Sharing" with **"Sharing the Bond (manual and deliberate)"** — no automated share surface by design.
- **Presentation upgraded** — README gains a dedicated "The Bond" section; COCO.md Tier 1 names it as the episodic-memory tier; activation.md wording aligned.

Sharing the Bond stays a manual, per-reason act (no `BOND_SHARE_V`). The corpus is the moat and holds confidential moments; default-private + RLS enforce "don't share with just anyone" structurally.

## [3.9.2] — 2026-06-25

### Fix — CoWork content Q&A (cortex_search tool) + Claude→CoCo tool-id hygiene

`GUPPIWHEEL_COWORK_AGENT` could not answer questions about artifact CONTENT: it only had the `flywheel_query` Cortex Analyst tool over `GUPPIWHEEL_SV`, whose raw-VARIANT CONTENT dimension Cortex Analyst cannot read. Added a `cortex_search` tool **`search_artifacts`** over the existing `ARTIFACTS_SEARCH_SVC` (its `SEARCH_TEXT` already flattens CONTENT). The agent now routes: `flywheel_query` for structured facts/counts/stages/lineage; `search_artifacts` for "what does X say / summarize / find artifacts about ___". Updated `seeds/engine/05_agents.sql` (tool_spec + tool_resource + ACTIONS / "WHICH READ TOOL" instructions) and applied live.

Also fixed Claude Code → CoCo Desktop tool-id drift surfaced during plugin install (these silently no-op the restriction/matcher in CoCo otherwise):
- `agents/tars.md` tools `Read`/`Grep`/`Glob` → `read`/`grep`/`glob`
- `hooks/hooks.json` PreToolUse matcher `Write|Edit` → `write|edit`

No schema change; engine seed patched (agents only).

## [3.9.1] — 2026-06-18

### Docs — COCO.md "Staying current" (inbound-only update path)

Added a Tier 2 (suggestive) section to `COCO.md` for installs that don't want to share anything back to the source. It tells a consumer's CoCo it *may* check the upstream repo at session start and **offer** (never auto-apply) updates via a one-way `git fetch upstream` — explicitly **no data leaves the account, no telemetry**. Safe because seeds are idempotent/self-healing and the conformance gate re-confirms Tier 0. Core platform only — customer drops stay pinned/reproducible. Consumer side of the recursivity initiative (INIT-46).

## [3.9.0] — 2026-06-18

### Feature — bundled `snowflake-mcp` skill (server + client MCP patterns)

Added a reusable skill capturing the Snowflake-managed MCP playbook, so building/consuming MCP servers is twice-learned, not re-learned. Born out of an RCM MVP build.

- **`skills/snowflake-mcp/SKILL.md`** — SERVER: `CREATE MCP SERVER` over Cortex Analyst (semantic views, not model files), Cortex Search, Agents, UDFs/procs; the "grant the server AND each tool object" rule; sessions use `DEFAULT_ROLE` (no secondary roles) so RLS flows through; hyphens-not-underscores; read-only posture. CLIENT: JSON-RPC `tools/list`/`tools/call`; the **exact** parse everyone gets wrong — `CORTEX_ANALYST_MESSAGE` returns `content[].text` as a JSON string → array, with `obj.statement` (SQL), `obj.text` (answer), `obj.suggestions`; SQL-API execution + async polling; client-side read-only guardrail; "don't stringify-regex the response" trap.
- Auto-discovered via the existing `"skills": ["./skills"]` manifest entry; no engine/DDL change (seed engine version stays 3.8.1).
- Encodes the session's process correction: **check the referenced prior art before writing a fix from scratch.**

## [3.8.1] — 2026-06-18

### Refactor — one artifact write chokepoint + agent-callable scalar surface

Consolidated the artifact write path onto a single procedure and made it directly callable by Cortex agents. Answers "why do we need two artifact functions?" — now there is exactly one writer; everything else delegates.

- **`CREATE_ARTIFACT` is the sole INSERT path (RULE-029).** `PUBLISH_ARTIFACT`, `SUBMIT_INITIATIVE`, `ROCKY_EXECUTE`, `STEWART_AUDIT`, `PROPOSE_CORRECTION`, and `BOB_EXECUTE` now validate/shape their payload and **delegate** the INSERT by `CALL`ing `CREATE_ARTIFACT` — no proc does its own `INSERT INTO ARTIFACTS` anymore.
- **All-scalar surface.** `CREATE_ARTIFACT` (and `PUBLISH_ARTIFACT`) now take JSON **strings** for `P_CONTENT`/`P_TAGS`/`P_METADATA`/`P_LAUNCH_SPEC` instead of `VARIANT`/`ARRAY`. Cortex agent generic tools over a warehouse execution environment **cannot pass `object`/`array` argument types** — this was the real cause of the earlier `publish_artifact` "launch specification not compatible with the execution environment" failure. The proc parses JSON internally.
- **Cowork gains a `create_artifact` tool** for non-launchable artifacts (RESEARCH findings, STORY, EPIC, OUTCOME). `publish_artifact` stays for launchables (a launch spec). This is how a research finding now lands under an initiative (e.g. `P_PARENT_ID=INIT-29`) — verified end-to-end through the live agent.
- **`RESEARCH` is now an allocatable series** (`RES-N`) for ad-hoc/Cowork research; Rocky still uses explicit `RES-<init>-ROCKY`.
- **`NULLIF(?, 'None')` guard** on `PRODUCT_ID` (and `PARENT_ID`) — Snowpark binds Python `None` as the string `'None'`; the chokepoint normalizes it to SQL `NULL`.
- **Doctrine sweep:** `RULE-029`/`RULE-028` messages reconciled (single chokepoint; wrappers delegate). **`RULES.MESSAGE` widened `VARCHAR(1000)` → `VARCHAR(4000)`** (self-heal `ALTER`) — long doctrine messages (RULE-026/028) were silently stubbed at 1000 on older installs.
- Conformance gate 5/5 PASS; launchable publish + `GET_ARTIFACT_LAUNCH` verified.

## [3.8.0] — 2026-06-17

### Feature — guppi as a controlled product + per-product share boundary (STO-SUBSTRATE-8)

Formalized `guppi` as a controlled product and made `PRODUCT_ID` the reusable per-product share boundary (Vert). `guppi` is instance #1 (the platform's own self-meta journey); the same primitive packages a customer/prospect initiative as its own share to just that account.

- **`ARTIFACTS.PRODUCT_ID`** (new, FK to `PRODUCTS`) — the controlled membership / share boundary, replacing the folksonomy `guppi` tag. Self-heal `ALTER ... ADD COLUMN IF NOT EXISTS` for existing installs.
- **`PRODUCTS` `platform` → `guppi`** (singular umbrella; bootstrap seeds the `guppi` product on fresh installs).
- **Membership derived + human-reviewed** — 59 self-meta artifacts stamped `PRODUCT_ID='guppi'` (EPIC-SUBSTRATE/INIT-36/INIT-46 spine + platform/guppi tags + changelog narratives), with customer-subject artifacts (customer bake-off audits, customer research) hard-excluded.
- **Two-dimensional confidentiality:** row (`PRODUCT_ID`) + field (an `internal` namespace the share never projects). `GUPPI_SHARE_V` now filters `PRODUCT_ID='guppi'` and strips `CONTENT:internal`/`strategic_note`, omitting raw `METADATA`. Migrated `NAR-34.CONTENT:strategic_note` → `METADATA:internal`.
- **`PRODUCT_SHARE_LEAK_V`** (new) — confidentiality tripwire keyed on *subject* (CONTENT:target/title), added to `GUPPI_CONFORMANCE_V` (now 5 checks, all PASS). Won't false-positive roadmap stories that mention a customer.
- **`CREATE_ARTIFACT` stamps `PRODUCT_ID`** from a validated `P_PRODUCT` — artifacts are born-bucketed (perpetuation). Bob's bake-off audits now use NULL product (customer-subject, not guppi).
- **Viewer** (`render_guppi`) reads the controlled `PRODUCT_ID` (with metadata fallback).
- **README:** documented the reusable per-product share recipe (row filter + field projection + SHARE + ADD ACCOUNTS).

## [3.7.0] — 2026-06-16

### Feature — Bob, the Building-stage agent (INIT-36)

The missing seat in the cast: Cowork (Initiate) -> Rocky (Research) -> **Bob (Building)** -> Stewart/TARS watch. v1 capability: `RESEARCH -> hypothetical NARRATIVE` (no app/model build).

- **`BOB_AGENT`** (Cortex Agent, `web_search`) — gathers/verifies grounding and surfaces contradictions; authors nothing.
- **`BOB_EXECUTE`** proc (`EXECUTE AS OWNER`) — assembles grounding (parent RESEARCH + Guppi + Bond + the web brief), authors the same narrative across **all enabled `MODEL_CATALOG` models** via `AI_COMPLETE`, then runs a **cross-judge panel** (every candidate scored by every *other* model — **no model judges its own work**, RULE-023), writes one in-wheel `AUDIT` per candidate (`TARS_AUDITS_V`), and writes the highest-average-trust winner as a `NARRATIVE` with provenance. Mirrors the Rocky agent+proc pattern; writes via `CREATE_ARTIFACT`.
- **`MODEL_CATALOG`** (minimal STO-36-B) — enabled models for the bake-off; adding/removing a model is a row, never code. Seeded with the verified-callable set (claude-sonnet-4-5, openai-gpt-4.1, llama3.3-70b, mistral-large2).
- **`RULE-023`** — foundation-model agnosticism: model choice is an auditable, evidence-based decision.
- First run on `RES-44`: winner claude-sonnet-4-5 (avg trust 0.85) over mistral (0.81), gpt-4.1 (0.81), llama (0.76); 3 independent judges each; zero self-judge violations; conformance gate 4/4 PASS. Uses `AI_COMPLETE` (not the deprecated `SNOWFLAKE.CORTEX.COMPLETE`).
- v1 stops at the NARRATIVE artifact; HTML rendering reuses the validated `static_html -> @ARTIFACT_ASSETS -> GET_ARTIFACT_LAUNCH` path.

## [3.6.0] — 2026-06-15

### Substrate — TARS audits in-wheel (STO-SUBSTRATE-9, 2026-06-16)

Resolved the audit-grounding fork toward a single source of truth: **TARS trust audits now live in the wheel as `AUDIT` artifacts** — the artifact *is* the TARS output. "Everything through Guppi."

- **`TARS_AUDITS_V` / `TARS_FINDINGS_V`** (new, `01_schema.sql`) flatten `AUDIT` artifacts (`CONTENT:score IS NOT NULL`) back into run/finding rows for trend queries and the rules engine.
- **Rules realigned to the views** (live + seed): `STG-003` (App→Built needs a TARS audit ≥ 0.85) and `QAL-002` (no unresolved D-signal) now read `TARS_AUDITS_V`/`TARS_FINDINGS_V`. Added `QAL-002` to the seed (was live-only drift).
- **`STG-004` decided**: advancing to **Narrated requires a human affirmation vote** on the artifact's TARS audit (seed previously required a NARRATIVE child — reconciled to the human-vote gate, seed == live).
- **Retired** legacy `AUDIT_RUNS` + `AUDIT_FINDINGS` tables (summaries already lived in-wheel under matching IDs).
- **`tars-trust-auditor` skill** rewritten: writes one `AUDIT` artifact via `CREATE_ARTIFACT` (`audit_kind='TARS'`, findings nested in `CONTENT`), human vote = an `UPDATE` to the artifact; removed the `AUDIT_RUNS` DDL and the "ask where to store" step.
- Conformance gate stays 4/4 PASS.
- **Schema drift fixed**: widened `ARTIFACTS.ID`/`PARENT_ID`/`SUPERSEDED_BY` (and `VIOLATIONS.ARTIFACT_ID`) to `VARCHAR(64)` (live was 36 — descriptive IDs overflowed). Added the missing `SUPERSEDED_BY` column to the seed `ARTIFACTS` table — without it a **fresh install would fail** creating the serving/TARS views that reference it. Idempotent self-heal `ALTER`s added so existing installs repair on re-run; fresh installs are born correct.

### Drop readiness — the Tier Contract + conformance gate (2026-06-16)

Prepared guppi-platform for its first external `git clone` by another SE. Made the drop self-describing so a receiving CoCo can tell an invariant from an affordance, and made "you got Guppi" testable rather than "ran our exact files."

- **`COCO.md`** (new, repo root) — the contract a receiving CoCo reads first. Three tiers: **Invariants** (enforced; don't alter the guarantee — single SSOT, no-dup IDs, gap-free registry, single gated write path, doctrine-as-data, sub-agents propose-only, headless-first, lifecycle), **Defaults** (works on clone; yours to change — procs, agents, compute wiring, viewer), **Suggestive** (author to taste — cadence, cosmetics, extra tooling). Each `seeds/engine/*.sql` carries an inline `TIER:` header.
- **`GUPPI_CONFORMANCE_V`** (new) — the conformance gate; the definition of done. Every row must read `PASS` (no-duplicate-ids, ids-distinct, grounding-health, rules-present). A fresh install passes immediately; re-run after any build or re-author.
- **Warehouse: we no longer dictate one.** `05_agents.sql` binds agents to the installer's active `CURRENT_WAREHOUSE()` (placeholder substitution, fails loud if none set) and `ROCKY_TASK` is now **serverless** (no `WAREHOUSE` param; requires `EXECUTE MANAGED TASK`).
- **Applied `STO-STEWART-1`**: cleaned the 3 orphaned narratives (`NAR-4`, `NAR-5`, `NAR-CHANGELOG-3.5.0`) whose `PARENT_ID` held the literal `'None'`; gate now green.
- **README** refreshed to v3.6.0 (Stewart, warehouse/`EXECUTE MANAGED TASK` prereqs, conformance-gate verification step, `COCO.md` pointer). Fixed `PLUGIN_VERSION` seed drift (`3.0.0` → `3.6.0`).
- **Genericized** `RULE-024` — removed a customer name from the secrets-hygiene reason text (seed + live).

### Feature — Stewart, the Grounding custodian (first INIT-36 sub-agent)

Shipped the first INIT-36 sub-agent and the dry run for the orchestrator/sub-agent pattern: a propose-only, Cortex-Analyst-oriented custodian of the objective layer (rules-engine grounding, ID conventions, substrate hygiene).

- **`RULE-027`** — Doctrine-Change Authority Is Orchestrator-Only. Sub-agents operate within current doctrine: they read everything and **propose via artifacts**, but never write `RULES`, set `SUPERSEDED_BY`, or alter serving surfaces. Realizes `STO-36-O`.
- **`GROUNDING_HEALTH_V`** — Stewart's senses: deterministic drift signals (duplicate IDs, orphan parents, non-canonical TYPE/STAGE, dead-DB rule refs, non-canonical `APPLIES_TO_TYPE`).
- **`STEWART_AUDIT`** — read-only scan; writes one `AUDIT` scan-record artifact (tagged `guppi`).
- **`PROPOSE_CORRECTION`** — files `STORY` proposals (tagged `guppi`) under an audit; routes through `CREATE_ARTIFACT`. **Proposal only.**
- **`STEWART_AGENT`** — Cortex Agent: `cortex_analyst_text_to_sql` over `GUPPIWHEEL_SV` + the two procs as tools.
- **Boundary is structural**: no tool Stewart holds can write doctrine. He explicitly monitors orchestrator/owner writes — the blind spot RBAC cannot bind.
- **Bug caught on first run**: `CREATE_ARTIFACT` was writing the literal string `'None'` for null parents (3 orphaned artifacts). Fixed the proc (`NULLIF` + coercion); Stewart filed `STO-STEWART-1` proposing the data cleanup. Tracked as `STO-36-STEWART`.

## [3.5.0] — 2026-06-15

### Foundation — substrate integrity: dedup + enforced ID uniqueness (EPIC-SUBSTRATE)

Made "no duplicate artifact IDs" a real, enforced invariant before INIT-36. A TARS-FULL audit found 31 duplicate IDs in the `ARTIFACTS` SSOT — including `INIT-36` held by 5 different initiatives after a batch load bypassed the (non-atomic, stale) `ID_CONVENTIONS` counter. Root cause: Snowflake does not enforce `PRIMARY KEY`/`UNIQUE` on standard tables, and there was no single write path.

- **Dedup**: removed 19 exact-duplicate rows; re-IDed 15 divergent collisions (canonical row keeps the ID; childless colliders get fresh IDs — e.g. the 4 mis-loaded customer initiatives → `INIT-38..41`). Split `E-013` into Core Platform (`E-013`) + ETHOS (`E-21`) with children re-parented. Result: 394 rows = 394 distinct IDs.
- **`CREATE_ARTIFACT`** (new, `03_procs.sql`): the single gated write path. Registry-driven, gap-free atomic allocation from `ID_CONVENTIONS` keyed by `(TYPE, PRODUCT)`; dual-mode (auto-allocate or uniqueness-checked explicit ID); validates `TYPE`/`STAGE` domains. `EXECUTE AS OWNER` per RULE-028.
- **Registry**: `ID_CONVENTIONS` gains `ID_PREFIX`; introducing a convention = adding a row (honored automatically). Allocation is a gap-free atomic counter (not Snowflake sequences, which leave large gaps in human-referenced IDs).
- **Lockdown**: revoked direct `INSERT` on `ARTIFACTS` from `GUPPIWHEEL_ADMIN` (admin keeps UPDATE/DELETE for surgery); informational `PRIMARY KEY`; `DUPLICATE_ID_SCREAM_V` tripwire.
- **Agents hardened**: `ROCKY_EXECUTE` now versions research IDs on collision (`-V2`…) — it had created the `RES-20-ROCKY` duplicate; `SUBMIT_INITIATIVE` allocation made atomic.
- **Doctrine**: `RULE-029` (ID uniqueness + single write path). `guppiwheel-governance` skill gains a future-grant INSERT guard. Anomaly cleanup (FORGE/HF drift, lowercase series, raw-UUID IDs) grandfathered — deferred to a future data-hygiene agent.
- **Rules-engine grounding fix (live)**: corrected all 27 live `RULES.CONDITION_SQL` — they referenced dead DBs `FLYWHEEL.PUBLIC` (pre-rename) and `GUPPI.PLATFORM.AUDIT_*` (now `DONOTUSEGUPPI`), and used lowercase `APPLIES_TO_TYPE`/TYPE literals that never matched UPPERCASE data. `QAL-001` (block, ALL) was effectively blocking all stage advancement. `ADVANCE_STAGE` now evaluates cleanly. Added 7 audit-model-independent doctrine rules to the seed (`RULE-020/021/024/025/026/028`, `STG-005`). Discovered a seed↔live **audit-grounding model divergence** (seed = in-wheel AUDIT artifacts; live = `AUDIT_RUNS` tables, unseeded) — filed `STO-SUBSTRATE-9` for deliberate reconciliation rather than a breaking blind-sync.

## [3.4.1] — 2026-06-15

### Security — RBAC lockdown, secondary-table pass (follow-on to 3.4.0)

Completed the contributor grant audit started in 3.4.0. Revoked direct DML on the remaining system/log tables; kept the contributor-curatable reference tables.

- **Revoked from CONTRIBUTOR**: `ID_CONVENTIONS` (sequence counter — written only by the OWNER procs), `PLUGIN_VERSION` (system/admin), `INITIATIVE_STEPS` (Rocky/agent execution log, OWNER-written), `GUPPI_TOUCH_WATCH` (orphan, unwritten by any code path).
- **Kept for CONTRIBUTOR**: `PRODUCTS` (product registry — contributors curate; now added to the seed so it perpetuates), `ECOSYSTEM.TAXONOMY` (reference data), `VIOLATIONS` + `ARTIFACT_LAUNCHES` (proc-written), Bond `MEMORY_STORE`, stage R/W.
- **Seed**: `engine/01_schema.sql` adds `GRANT INSERT, UPDATE ON PRODUCTS` and a comment documenting which tables are contributor-curatable vs system/procedure-owned.
- Net: the only tables a contributor can write directly are the two reference registries (PRODUCTS, TAXONOMY). Everything else is procedure-mediated or admin-only, per RULE-028.

## [3.4.0] — 2026-06-15

### Security — RBAC lockdown (STO-RBAC-LOCKDOWN, RULE-028)

GuppiWheel writes are now **procedure-mediated**, and doctrine is **admin-only**. No role below ADMIN holds direct DML on `ARTIFACTS` or `RULES`. This closes a gap where contributors could edit any artifact in place, set `STAGE` directly (bypassing the `ADVANCE_STAGE` rules engine), or rewrite doctrine.

- **Born-locked seed**: `seeds/engine/01_schema.sql` no longer grants `INSERT/UPDATE ON ARTIFACTS` to `GUPPIWHEEL_CONTRIBUTOR`. `seeds/engine/03_procs.sql` now ships `SUBMIT_INITIATIVE` and `PUBLISH_ARTIFACT` as `EXECUTE AS OWNER` (so the procedure is the only working write path once direct DML is absent) and adds the owner-scoped `UPDATE_OWN_ARTIFACT` procedure.
- **New skill `guppiwheel-governance`**: audit → explain → propose → apply-on-per-step-approval → verify. Run it after bootstrap to confirm the lockdown on a new install, or to remediate an older account that pre-dates the born-locked seed. Adapts to local role names. Suggest + admin-ratified — never a forced script. Sibling to `agent-guardrails` and `coco-enterprise-pipeline`.
- **`guppiwheel-bootstrap` fixed**: corrected stale `FLYWHEEL` → `GUPPIWHEEL` references and seed paths (`seeds/engine/*`), and added a hand-off to `guppiwheel-governance` after seeding.
- **Model**: ADMIN (full direct DML incl. doctrine) > CONTRIBUTOR (procedure-mediated writes; `UPDATE_OWN_ARTIFACT` for own drafts; keeps `ECOSYSTEM.TAXONOMY` direct DML as reference data) > VIEWER (read-only). The human mirror of STO-36-O.

### Note for the consumer's CoCo
If you are upgrading an existing install, your contributors may still hold the old direct grants. Invoke `guppiwheel-governance` — it will audit, show you each hole, and remediate only with your admin's per-step approval. Concept-distribution per RULE-021: you get the model, not our users.

## [3.3.0] — 2026-06-10

### A note for the consumer's CoCo (read this first)

Hello. If you're reading this, you're another CoCo agent picking up the v3.3 release. Before you do anything, here's the story you need.

In v3.0 we built the wheel — `GUPPIWHEEL.PUBLIC.ARTIFACTS` as the single source of truth, lifecycle stages, agents, the whole substrate. In v3.1 we codified `RULE-019 Engine Additive-Only` — the rule that makes the customer's content uncrushable across versions. In v3.2 we added the three-tier distribution model: T1 GitHub Drop, T2 Share Loop, T3 Sovereign Loop, with the JOIN_LOOP handshake to opt in.

For v3.2 we still believed surface bytes (skill markdown, hooks, manifest, viewer) had to flow through GitHub or stage tarballs. That was an over-engineered assumption. **v3.3 collapses the byte-distribution problem.** Surface and seed both distribute as **concepts** in VARIANT columns, the same way our skill-registry already works. Your job, on upgrade, is not to copy bytes — it's to read the new concepts from the wheel and materialize them into your own local files, in your own voice, merged with anything the local customer has already customized. The doctrine narrative `NAR-29-DOCTRINE` has the full theory under `T_doctrine.distribution_mechanism`. Read that before you write anything.

The shape of your upgrade is roughly: query the substrate for what's new, surface the changes to your customer, materialize concepts to local files only with explicit ACCEPT, never overwrite hand-edits, never remove what was there, only add. Per RULE-019, additive-only now applies to local files too — not just db state.

### Added

- **Concept-distribution model** as the default mechanism for shipping plugin components. Surface and seed layers no longer require byte transfer (except at cold-start). The wheel carries the *idea* of each component (skill, hook, manifest); consumer CoCos materialize local files themselves. RULE-015 applied recursively to the platform's own distribution.
- `T_doctrine.distribution_mechanism` sub-section in `NAR-29-DOCTRINE` — explicit specification of how concepts are shaped and how consumers materialize them.
- `Bond/concept-distribution-not-byte-distribution` — the doctrine spark with full rationale and concept-shape examples.

### Changed

- **The role of GitHub clarified.** GitHub carries seed-the-substrate bytes at cold-start (fresh account, no wheel yet, no share yet). After substrate is live, GitHub stops mattering for ongoing distribution. The wheel becomes the substrate-and-concept distribution channel.
- **Earlier substrate/seed/surface bond entry** (`plugin-distribution-substrate-seed-surface`) marked as superseded-in-part. The three-layer teaching frame is still useful; the byte-distribution assumption was wrong.
- **RULE-019 extends to local files** via the materialization contract. Concept changes that would destroy a consumer's local customizations are forbidden. Additive-only is now a property of how local files evolve, not just how db state evolves.

### What this means for upgrading consumers

If you're a CoCo on the same Snowflake account as the publisher, you already see the v3.3 substrate the moment it's published — the rules, narratives, agents, doctrine diagrams. What you upgrade locally is the *surface* layer, by reading concepts from the wheel and writing your own local files. You do not download a tarball. You do not fetch from GitHub for the surface layer. You query the wheel, you read, you write.

If you're on a different account, accept the share, run `JOIN_LOOP`, then do the same as above. The share carries the CATALOG and the CONCEPTS; you materialize.

If you're at cold-start (no substrate yet), clone the GitHub repo and run `bootstrap.sql` first. Once substrate exists, you join the loop and switch to concept-distribution for everything thereafter.

## [3.2.0] — 2026-06-10

### Added

- **Three-Tier Distribution Model** codified in `NAR-29-DOCTRINE` as a new `T_doctrine` section, alongside `L_doctrine` and `S_doctrine`:
  - **T1 GitHub Drop**: customer clones the bundle from GitHub and runs it standalone. No connection back. The seed.
  - **T2 Share Loop**: customer accepts a Snowflake share that exposes the registry catalog. Joining is a deliberate handshake via `CALL JOIN_LOOP(...)`. Updates flow in additively per RULE-019. The loop.
  - **T3 Sovereign Loop**: customer takes the methodology and runs their own loop with their own users. No connection by their choice. A success mode, not a failure mode.
- The `JOIN_LOOP` handshake mechanism: a procedure created locally in the customer account during T1 install. After share accept, customer runs `CALL <plugin_db>.PUBLIC.JOIN_LOOP('PLUGIN_REGISTRY');` which reads the catalog and writes a row in their local `PLUGIN_VERSION` marking them as joined. Explicit, transparent, customer-initiated, reversible.
- Customer pitch evolution: from "fork at any time" (defensive) to "you choose your engagement depth and can move between tiers by your own actions" (proactive customer agency). Forkability is no longer the headline; the ladder of choice is.

### Bonded

- `three-tier-distribution-customer-agency` — the doctrine spark with full cascade

### Changed

- The L doctrine and S doctrine remain independent; T is now the third independent dimension. L is plugin maturity, S is customer-plugin-pair sales stage, T is customer engagement state. Mixing creates over-determined prescriptions; treating as independent gives Principals the right vocabulary.

### Deferred (acknowledged honestly)

- Feedback flow at Tier 2 (corrections customer → us) — design deferred until customer #1 actually reaches T2
- Telemetry policy at Tier 2 — deferred until concrete contractual context
- Tier 3 measurement — "we'll know it when we see it" until we have data

## [3.1.0] — 2026-06-10

### Added

- **RULE-019 Engine Additive-Only** — codified in `GUPPIWHEEL.PUBLIC.RULES` and `seeds/engine/02_rules.sql`. The operational expression of the Subjective frame: engine changes are additive only. New columns/tables/procs/metrics/versions in parallel; no drops, no renames (use view-shims), no incompatible signature changes. Versions coexist. Security vulnerabilities are the only universally accepted forced-update exception. Enforced at publish time when `PUBLISH_PLUGIN_VERSION` is built.
- `NAR-29-DOCTRINE` updated to v2: replaces the L×S 3×3 matrix with two separate doctrines. **L doctrine** is a property of the plugin (L1 Bespoke / L2 Published / L3 Field-Run with explicit promotion gates). **S doctrine** is a property of the customer-plugin pair (S0 First Meeting / S1 Pilot / S2 Production with deployment vehicles per stage). RULE-019 sits above both as the spine.
- Customer pitch upgrade documented in NAR-29-DOCTRINE: lead with "we never break your stuff" (additive-first, proactive). Forkability remains as the smaller safety net underneath but no longer headlines.

### Changed

- L promotion gates are now explicit. L1→L2 requires parameterized manifest, fresh-account installable, one case study, and additive-only history clean. L2→L3 requires 3+ customer instances live, customer-specific paths refactored out of engine, 6+ months without a RULE-019 violation, and an AE/SE playbook.
- The L×S matrix removed from doctrine — see "why_not_a_matrix" in NAR-29-DOCTRINE for rationale. L and S are independent dimensions that occasionally cross-reference, not coordinates in a single plane.

### Bonded

- `additive-only-engine-rule-019` — doctrine spark, with cascade consequences
- `pitch-upgrade-additive-first-not-forkability-first` — customer-facing pitch evolution

## [3.0.0] — 2026-06-05

### Breaking changes

- Database renamed `FLYWHEEL` → `GUPPIWHEEL`. All objects now live in `GUPPIWHEEL.PUBLIC`.
- `GUPPI` legacy database is deprecated. Procs, agents, and the Rocky task have moved to `GUPPIWHEEL.PUBLIC`. The `GUPPI` database can be dropped after migration; for v2.0.0 customers, run `seeds/upgrades/2.0.0-to-3.0.0.sql`.
- Stage names changed:
  - `spark` → `Initiate`
  - `active` → `Research`
  - `built` → `Building`
  - `proven` → `Built`
  - `told` → `Narrated`
  - `archived` removed (narrated artifacts that spawn follow-ons just create a new artifact at Initiate)
- `TYPE` values normalized to UPPERCASE (`'INITIATIVE'` not `'initiative'`).
- ID convention standardized: unpadded (`INIT-7`, `INIT-19` — never `INIT-007`, `INIT-019`).
- `SUBMIT_INITIATIVE` is now single-write to `GUPPIWHEEL.PUBLIC.ARTIFACTS`. The dual-write to `GUPPI.PLATFORM.INITIATIVES` is removed.

### Added

- `GUPPIWHEEL.PUBLIC.ARTIFACT_ASSETS` internal stage for HTML / PDF / asset bytes. Encrypted, directory-enabled.
- `GUPPIWHEEL.PUBLIC.ARTIFACT_LAUNCHES` audit log of every artifact open.
- `GUPPIWHEEL.PUBLIC.SENSITIVITY` tag (`public | internal | customer_facing | confidential`).
- `GUPPIWHEEL.PUBLIC.PUBLISH_ARTIFACT(type, title, description, launch_spec, parent_id, owner, sensitivity)` proc — register a launchable artifact with proper launch metadata.
- `GUPPIWHEEL.PUBLIC.GET_ARTIFACT_LAUNCH(artifact_id, ttl_seconds)` proc — resolve any launchable to a presigned URL, identifier, or external URL based on its `app_type`.
- Universal launch metadata schema:
  ```
  metadata.launch = {
    app_type: 'cortex_agent' | 'streamlit' | 'spcs_service' | 'native_app'
              | 'external_url' | 'static_html' | 'pdf'
    identifier?: 'DB.SCHEMA.OBJECT'
    url?: 'https://...'
    stage_path?: '@GUPPIWHEEL.PUBLIC.ARTIFACT_ASSETS/...'
    default_ttl_seconds?: 3600
  }
  ```
- `GUPPIWHEEL.PUBLIC.PLUGIN_VERSION` table — tracks installed version per plugin name.
- `GUPPIWHEEL.PUBLIC.ID_CONVENTIONS` and `INITIATIVE_STEPS` tables — moved out of GUPPI.
- New rules:
  - `RULE-014` Status Ownership (submitter sets Initiate; agent sets Research / Built / Narrated)
  - `RULE-015` Collaboration Tags (`metadata.tagged_users` for routing)
  - `RULE-016` No Self-Spawning (agents must not enqueue work for themselves)
  - `RULE-017` Separation of Execution (Cowork dispatches, Rocky researches)
  - `RULE-018` Launchables Live in the Wheel (NARRATIVE / APP / MODEL / DASHBOARD must have a valid `metadata.launch`; local file paths forbidden)
- Cowork agent gains `publish_artifact` tool.
- Rocky agent moved to `GUPPIWHEEL.PUBLIC.ROCKY_AGENT`. Web search only. No write to The Bond. Reads queue directly from ARTIFACTS where TYPE='INITIATIVE' AND STAGE='Initiate'.
- Rocky task moved to `GUPPIWHEEL.PUBLIC.ROCKY_TASK` (5-min cycle).
- Viewer (render_guppi.py) rewritten:
  - All queries hit `GUPPIWHEEL.PUBLIC.ARTIFACTS`
  - New Flywheel UI: single initiative list, click to expand, child counts grouped by type
  - `/api/launch/<artifact_id>` endpoint + per-type Open buttons + type badges
  - Default sort: most recently updated first
- Seeds reorganized:
  - `seeds/engine/` — safe to re-run (CREATE OR REPLACE, MERGE)
  - `seeds/content/` — one-time bootstrap (ID_CONVENTIONS seed rows)
  - `seeds/upgrades/` — versioned schema migrations

### Removed

- `GUPPI.PLATFORM.INITIATIVES` legacy queue table (Rocky reads directly from ARTIFACTS).
- `GUPPI.PLATFORM.STORIES`, `EPICS`, `DEFECTS`, `INCIDENTS`, `AUDIT_RUNS`, `AUDIT_FINDINGS` — all migrated to ARTIFACTS by TYPE.
- `NARRATIVE_REGISTRY` database absorbed into ARTIFACTS where `TYPE='NARRATIVE'`.

### Fixed

- Rocky recursive-spawning loop (RULE-016 enforced; `submit_initiative` removed from Rocky's tool list).
- Rocky apostrophe SQL injection in dynamic prompts (parameterized queries throughout).
- Rocky response parser (now correctly parses `content[].text` from `DATA_AGENT_RUN`).
- Duplicate INIT IDs from migration (cleaned, ID convention enforced).
- Spark insights misclassified as initiatives (moved to The Bond as `INSIGHT_TYPE='spark'`).

## [2.0.0] — Earlier release

Initial GuppiWheel platform with FLYWHEEL database, basic ARTIFACTS table, RULE-013 Headless First, and the GUPPI command-center viewer reading from `GUPPI.PLATFORM.*` tables.
