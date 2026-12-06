# The Hermes Memory System

Hermes remembers in three layers: a fast, curated, file-backed **core memory** that rides in the system prompt; a durable **session store** indexed by SQLite FTS5 that the agent can search at zero LLM cost; and an optional **pluggable external memory backend** that trades speed for cross-service persistence. All three are coordinated by a single orchestrator, the `MemoryManager`, so that the agent never pays for more than one memory tax per turn.

> A note on the source layout: session storage now sits behind a backend-neutral **`persistence/` package** and the `persistence_assembly.open_persistence()` entry point. The SQLite implementation lives under `persistence/sqlite/`, with backend-neutral repository protocols, typed records, and an error taxonomy in `persistence/`. The old `hermes_state.py` facade and its `hermes_state_*` mixin modules have been removed: `hermes_state.py` remains only as a deprecated compatibility shim for external plugins (removal target v0.27.0), while `hermes_state_common.py`, `hermes_state_registry.py`, and `hermes_state_loop_guard.py` retain small compatibility surfaces. New code should open a profile-scoped store handle rather than import `SessionDB`.

> Design principle: *per-conversation prompt caching is sacred.*  Any component that mutates past context, swaps toolsets, or rebuilds the system prompt mid-conversation invalidates the cache and multiplies the user's cost. The memory system therefore **freezes the system-prompt snapshot for the entire session**; mid-session writes land on disk (and in external backends) but do not touch the prompt prefix.

---

## 1. Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              AIAgent (run_agent.py)                         │
│  ┌─────────────────────┐  ┌──────────────────┐  ┌────────────────────────┐ │
│  │   MemoryStore       │  │   session store  │  │   MemoryManager        │ │
│  │ (memory_tool_store) │  │ (persistence/)   │  │ (agent/memory_manager) │ │
│  │                     │  │                  │  │                        │ │
│  │  MEMORY.md          │  │  state.db        │  │  builtin provider      │ │
│  │  USER.md            │  │  FTS5 + trigram  │  │  + 0..1 external       │ │
│  └────────┬────────────┘  └────────┬─────────┘  └───────┬────────────────┘ │
│           │                        │                    │                  │
│           ▼                        ▼                    ▼                  │
│     System prompt              session_search        sync_all /              │
│     (frozen snapshot)          tool (FTS5)          prefetch_all            │
│                                                              │              │
│                                                              ▼              │
│                                                     External provider(s)    │
│                                                     (Byterover, OpenViking, │
│                                                      Holographic, ...)      │
└─────────────────────────────────────────────────────────────────────────────┘
```

The agent interacts with memory through four surfaces:

| Surface | Lives in | Scope | Cost |
|---|---|---|---|
| Core memory (curated notes) | `tools/memory_tool_store.py` — `MemoryStore` | Global, across all sessions | File I/O only |
| Session storage | `persistence/` + `persistence_assembly.py`; SQLite backend in `persistence/sqlite/` | Per-session messages & metadata | SQLite + FTS5 |
| Session search | `tools/session_search_tool.py` | Cross-session recall | Zero LLM cost |
| External memory providers | `plugins/memory/<name>/` + user-installed/catalog plugins | Backend-specific persistence | Network/daemon (async) |

---

## 2. Core Memory: Curated, Compact, Prompt-Resident

The built-in memory is the oldest and most stable layer. It consists of two plain-text files living under `$HERMES_HOME/memories/`:

- `MEMORY.md` — the agent’s own notes (project conventions, learned facts, tool quirks, environment state).
- `USER.md` — what the agent knows about the user (preferences, style, workflow habits).

These files are read **once** at agent startup, parsed into entries delimited by the section sign `§`, and injected into the system prompt as a frozen snapshot. Because the snapshot never changes mid-session, the API provider’s prompt-cache prefix remains byte-identical across every turn.

### 2.1 MemoryStore (`tools/memory_tool_store.py`)

`MemoryStore` was split out of `tools/memory_tool.py` (which keeps the tool wrapper, config wiring, and write-approval glue) into `tools/memory_tool_store.py`. It is a small, bounded, file-backed append-only (plus patch/remove) store. Its design priorities are:

1. **Bounded size** — character limits, not tokens, because character counts are model-independent. Defaults: `2200` chars for `MEMORY.md`, `1375` for `USER.md`; both are configurable per surface.
2. **Per-target enablement** — each surface can be disabled in config (`memory_enabled`, `user_profile_enabled`); the tool schema is rebuilt so a disabled target is not offered to the model at all.
3. **Atomic durability** — writes use `tempfile.mkstemp` + `os.replace`, and a cross-process advisory lock (fcntl on Unix, msvcrt on Windows) serialises mutating writers so concurrent Hermes processes (CLI + gateway + Desktop backend) cannot interleave read-modify-write cycles.
4. **External-drift detection** — because users may append to `MEMORY.md` via the `patch` tool, shell redirection, or a concurrent session, `MemoryStore` detects non-roundtrippable content and refuses the mutation, surfacing a backup path so the operator can reconcile. Layout differences alone (blank lines around `§`, padding) are *not* drift; only content that does not round-trip back to a clean entry list is.
5. **Security scanning** — every `add`/`patch` is scanned with the shared `approval/threat_patterns.py` library at `"strict"` scope, and load-time entries are also screened so a poisoned on-disk file cannot inject adversarial prompts into the system prompt. Blocked entries are replaced with `[BLOCKED: …]` placeholders in the snapshot but kept in live state so the user can inspect and remove them.
6. **Consolidation-failure cap** — when the store is at capacity, the model is expected to consolidate (replace + prune) before adding. Failed at-capacity consolidation attempts are counted per turn (reset at each turn boundary); past the cap the store returns a dedicated failure class instead of letting the model spin.

#### Entry lifecycle

Entries are stored as a flat list separated by `\n§\n`. Deduplication (`dict.fromkeys`) runs at load time. The advertised actions are `add`, `patch`, and `remove`; `action="read"` returns the live entries. `patch` is the targeted-edit operation: it takes `old_text` plus the replacement `content` (or its `new_text` alias) and changes one exact span inside the matching entry. `remove` also uses substring matching — the model refers to `"old_text"` and the store finds the first entry containing it. `replace` remains an internal/legacy operation for staged-approval replay and external callers, but is no longer part of the advertised schema. When multiple entries match, the tool returns an error with previews so the caller can disambiguate.

#### Batch operations

The `apply_batch(target, operations)` method enables multiple `add`/`patch`/`remove` operations in a single atomic call. The tool exposes this via the `operations` array parameter — each item is `{action, content?, old_text?}`. The batch works on a copy and only commits to disk if every operation validates, so a single poisoned op rejects the whole batch without corrupting the file.

#### Snapshot vs. live state

```python
# Frozen at load_from_disk() — injected into system prompt
_system_prompt_snapshot: {"memory": "…", "user": "…"}

# Mutated by tool calls — persisted to disk immediately
memory_entries: List[str]
user_entries:   List[str]
```

`format_for_system_prompt(target)` returns the snapshot, while `memory_tool(action="read")` returns the live state. This split is the caching contract in action.

### 2.2 Tool wiring (`tools/memory_tool.py` → `tools/calls.py`)

The `memory` tool is one of four *agent-level tools* intercepted before registry dispatch because it needs the agent’s live `MemoryStore` instance. `run_agent.py` injects the store into the tool handler; the tool never instantiates its own store.

#### Write-approval gate (`approval/write_approval.py`)

When `memory.write_approval: true` is set in config, mutating actions (`add`, `patch`, `remove`) are gated:

- **Interactive CLI** — an inline `approve / deny / stage` prompt blocks the turn.
- **Gateway / background / script** — the write is *staged* to `$HERMES_HOME/pending/memory/<id>.json` and surfaced via `/memory pending` for later review.

Staging prevents autonomous runs from silently poisoning memory. When a staged (or approved) write is finally applied, `MemoryStore` supports **pinned matched entries**: the `resolve_entry`/`resolve_batch_entries` calls capture the *full* entry each `old_text` selected at request time, and approval applies to exactly that entry — re-running the substring search at approve time could otherwise hit a newer entry that still contains it.

---

## 3. Session Storage: The SQLite State Machine (`persistence/`)

Every message, session boundary, compression event, and tool call is persisted to `state.db`, a SQLite database under `$HERMES_HOME`. It replaces the older per-session JSONL files and powers both analytics (dashboard, TUI sidebar) and the zero-cost `session_search` recall tool. Application code reaches it through `persistence_assembly.open_persistence()` and the backend-neutral repository protocols in `persistence/`; the SQLite implementation is in `persistence/sqlite/`. `hermes_state.py` is now a compatibility shim for external plugins; the old `SessionDB` mixin modules are gone.

### 3.1 Schema

The canonical DDL lives in `persistence/sqlite/_schema_ddl.py` (`SCHEMA_SQL`); the store is at `SCHEMA_VERSION = 35`. Schema-version bumps v33–v35 are data-only migrations. The core tables:

```sql
CREATE TABLE schema_version (version INTEGER NOT NULL);

CREATE TABLE system_prompts (
    hash TEXT PRIMARY KEY,        -- content-addressed; sessions reference it
    prompt TEXT NOT NULL
);

CREATE TABLE sessions (
    id TEXT PRIMARY KEY,
    source TEXT NOT NULL,          -- 'cli', 'telegram', 'discord', 'cron', ...
    created_source TEXT,           -- provenance of the row (immutable, #56439)
    user_id TEXT, session_key TEXT, chat_id TEXT, chat_type TEXT,
    thread_id TEXT, display_name TEXT, origin_json TEXT,
    expiry_finalized INTEGER DEFAULT 0,
    model TEXT,
    model_config TEXT,             -- JSON blob
    system_prompt TEXT,
    system_prompt_hash TEXT,       -- FK -> system_prompts(hash)
    parent_session_id TEXT,
    started_at REAL NOT NULL,
    ended_at REAL,
    end_reason TEXT,               -- 'compression', 'branched', 'user_exit', ...
    message_count INTEGER DEFAULT 0,
    tool_call_count INTEGER DEFAULT 0,
    input_tokens INTEGER DEFAULT 0, output_tokens INTEGER DEFAULT 0,
    cache_read_tokens INTEGER DEFAULT 0, cache_write_tokens INTEGER DEFAULT 0,
    reasoning_tokens INTEGER DEFAULT 0,
    cwd TEXT, git_branch TEXT, git_repo_root TEXT,
    git_metadata_generation INTEGER NOT NULL DEFAULT 0,
    billing_provider TEXT, billing_base_url TEXT, billing_mode TEXT,
    estimated_cost_usd REAL, actual_cost_usd REAL,
    cost_status TEXT, cost_source TEXT, pricing_version TEXT,
    title TEXT, title_source TEXT,
    last_activity_at REAL, last_activity_description TEXT, last_activity_provenance TEXT,
    api_call_count INTEGER DEFAULT 0,
    handoff_state TEXT, handoff_platform TEXT, handoff_error TEXT,
    compression_failure_cooldown_until REAL, compression_failure_error TEXT,
    compression_fallback_streak INTEGER NOT NULL DEFAULT 0,
    compression_ineffective_count INTEGER NOT NULL DEFAULT 0,
    compression_recovery_deadline REAL,
    compression_overload_streak INTEGER NOT NULL DEFAULT 0,
    profile_name TEXT, transport_profile TEXT,
    rewind_count INTEGER NOT NULL DEFAULT 0,
    archived INTEGER NOT NULL DEFAULT 0,
    auto_archived INTEGER NOT NULL DEFAULT 0,
    pinned INTEGER NOT NULL DEFAULT 0, hidden INTEGER NOT NULL DEFAULT 0,
    last_read_at REAL, tool_names TEXT,
    FOREIGN KEY (parent_session_id) REFERENCES sessions(id),
    FOREIGN KEY (system_prompt_hash) REFERENCES system_prompts(hash)
);

CREATE TABLE messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT NOT NULL REFERENCES sessions(id),
    role TEXT NOT NULL,
    content TEXT,
    tool_call_id TEXT,
    tool_calls TEXT,               -- JSON blob
    tool_name TEXT,
    effect_disposition TEXT,       -- disposition of a tool's effect (v21)
    timestamp REAL NOT NULL,
    token_count INTEGER,
    finish_reason TEXT,
    reasoning TEXT, reasoning_content TEXT, reasoning_details TEXT,
    codex_reasoning_items TEXT, codex_message_items TEXT,
    platform_message_id TEXT,
    observed INTEGER DEFAULT 0,
    _compressed_summary INTEGER NOT NULL DEFAULT 0,
    active INTEGER NOT NULL DEFAULT 1,
    compacted INTEGER NOT NULL DEFAULT 0,     -- archived behind a compaction summary, still durable
    api_content TEXT,              -- byte-fidelity sidecar of what the API actually saw
    display_kind TEXT, display_metadata TEXT,
    display_identity BLOB, display_order INTEGER,   -- stable transcript-display identity
    message_uid TEXT,              -- durable per-row identity for resume/repair
    absorbed_message_uids TEXT,    -- uids folded into this row by compaction
    tool_call_uids TEXT, tool_call_uid TEXT  -- per-occurrence uid pairing calls with results
);

CREATE TABLE session_model_usage (
    session_id TEXT NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    model TEXT NOT NULL,
    billing_provider TEXT NOT NULL DEFAULT '',
    billing_base_url TEXT NOT NULL DEFAULT '',
    billing_mode TEXT NOT NULL DEFAULT '',
    task TEXT NOT NULL DEFAULT '', -- auxiliary task class (compression, titles, ...)
    api_call_count INTEGER NOT NULL DEFAULT 0,
    input_tokens INTEGER DEFAULT 0, output_tokens INTEGER DEFAULT 0,
    cache_read_tokens INTEGER DEFAULT 0, cache_write_tokens INTEGER DEFAULT 0,
    reasoning_tokens INTEGER DEFAULT 0,
    estimated_cost_usd REAL DEFAULT 0, actual_cost_usd REAL DEFAULT 0,
    cost_status TEXT, cost_source TEXT,
    first_seen REAL, last_seen REAL,
    PRIMARY KEY (session_id, model, billing_provider, billing_base_url, billing_mode, task)
);

CREATE TABLE state_meta (key TEXT PRIMARY KEY, value TEXT);

CREATE TABLE compression_locks (
    session_id TEXT PRIMARY KEY, holder TEXT NOT NULL,
    acquired_at REAL NOT NULL, expires_at REAL NOT NULL
);

CREATE TABLE session_turn_leases (
    conversation_id TEXT PRIMARY KEY, holder TEXT NOT NULL,
    acquired_at REAL NOT NULL, expires_at REAL NOT NULL
);

CREATE TABLE gateway_routing (
    scope TEXT NOT NULL DEFAULT '', session_key TEXT NOT NULL,
    entry_json TEXT NOT NULL, updated_at REAL NOT NULL,
    PRIMARY KEY (scope, session_key)
);

CREATE TABLE gateway_hygiene_state (session_key TEXT PRIMARY KEY, failure_streak INTEGER NOT NULL DEFAULT 0);

CREATE TABLE conversation_generations (
    source TEXT NOT NULL, session_key TEXT NOT NULL,
    generation INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (source, session_key)
);

CREATE TABLE gateway_heartbeats (
    backend_id TEXT PRIMARY KEY, pid INTEGER NOT NULL,
    started_at REAL NOT NULL, last_heartbeat REAL NOT NULL,
    profile TEXT NOT NULL DEFAULT '', host TEXT NOT NULL DEFAULT ''
);

CREATE TABLE async_delegations (
    delegation_id TEXT PRIMARY KEY,
    origin_session TEXT NOT NULL,
    origin_ui_session_id TEXT NOT NULL DEFAULT '',
    origin_session_id TEXT NOT NULL DEFAULT '',
    parent_session_id TEXT,
    state TEXT NOT NULL,
    dispatched_at REAL NOT NULL, completed_at REAL, updated_at REAL NOT NULL,
    event_json TEXT, result_json TEXT, task_json TEXT,
    delivery_state TEXT NOT NULL DEFAULT 'pending',
    delivery_attempts INTEGER NOT NULL DEFAULT 0, delivered_at REAL,
    delivery_claim TEXT, delivery_claimed_at REAL,
    owner_pid INTEGER, owner_started_at INTEGER
);
```

An index on `async_delegations(delivery_state, completed_at)` supports efficient polling for pending deliveries; display-related message indexes and the `message_uid` minting trigger are created in a deferred pass (`DEFERRED_INDEX_SQL`) that runs after `_reconcile_columns()` so legacy databases get them too. Later schema revisions also add `runtime_epoch`, `session_admissions`, `worker_executions`, `worker_receipts`, and `resumable_subagents` (the durable records behind `delegate_task(action="continue")`).

A few of the newer mechanisms deserve their own notes:

- **`system_prompts`** — system prompts are content-addressed by hash and sessions reference the hash, so identical prompts are stored once.
- **`conversation_generations`** — a never-garbage-collected, monotonic per-peer counter. A gateway conversation key is per-chat and outlives any single conversation on it; deriving the prompt-cache affinity scope from session rows cannot prove non-reuse (deletes and prunes remove the evidence), so each conversation boundary increments this counter instead and a generation is never re-issued to a peer, closing the ABA where a new conversation inherits a retired affinity identity.
- **`gateway_heartbeats`** — each gateway/tui-gateway backend registers a heartbeat row so the startup orphan sweep can tell a dead holder from an idle one on a shared `state.db`.
- **`session_turn_leases`** — per-conversation turn ownership, swept when holders die (see §3.2 and §3.6).

Two FTS5 virtual tables index message content:

- `messages_fts` — standard `unicode61` tokenizer for English/ASCII search.
- `messages_fts_trigram` — `tokenize='trigram'` for CJK substring search.

Both are external-content tables over a stable projection view (`messages_fts_src`): tool-result rows are indexed as a bounded prefix rather than in full, and the view, triggers, and backfill all share one content expression so FTS5's `rebuild`/integrity checks always agree with the stored tokens. This closed the recurring `fts5` checksum-mismatch drift where the index and the table disagreed on what had been indexed. A deferred-rebuild protocol (state_meta keys `fts_rebuild_high_water` and `fts_rebuild_progress`) tracks which rows are in the index while a background rebuild is pending, and every trigger gates on that predicate — firing an external-content delete for a row that is not in the index corrupts it. The current layout is `FTS_STORAGE_VERSION = 3`; the stable `messages_fts_src` projection means the triggers, rebuilds, and integrity checks all read exactly the same indexed content.

### 3.1.1 Per-model usage attribution (`session_model_usage`, v20)

The `sessions` row stores only one `(model, billing_provider)` pair, so a mid-session `/model` switch would attribute every token to the initial model (issue #51607). Schema v20 introduces the `session_model_usage` table to record per-API-call token deltas keyed by `(session_id, model, billing_provider, billing_base_url, billing_mode)`.

`update_token_counts()` now records each incremental call's delta via `_record_model_usage()`, which runs inside the caller's write transaction (after the `sessions` UPDATE) so per-model rows stay consistent with the summary row. When the caller omits the model/provider, `_record_model_usage()` falls back to the values already recorded on the session row — the same COALESCE-from-session behaviour the summary update uses. Absolute cumulative updates (which cannot be split back into per-model routes) are skipped; Insights reconciles any positive residual against the aggregate session row instead.

The PK has since gained a `task` dimension (the auxiliary task class — compression, titles, etc.), so side-task spend is attributed separately from the main conversation rather than polluting the main model's numbers.

The v20 migration seeds one usage row per historical session from the aggregate totals on `sessions` using `INSERT OR IGNORE` so it is idempotent: if newer code already wrote a `(session_id, model, provider)` row, the PK conflict skips the stale aggregate rather than doubling it.

### 3.1.2 Durable delegation persistence (`async_delegations`, v21)

The `async_delegations` table provides durable persistence for asynchronous task delegations. Each row records a delegation's lifecycle from dispatch through delivery:

- `delegation_id` — unique identifier for the delegation.
- `origin_session` / `parent_session_id` — the session that spawned the delegation.
- `state` — current delegation state (e.g. dispatched, completed).
- `dispatched_at` / `completed_at` / `updated_at` — lifecycle timestamps.
- `event_json` / `result_json` / `task_json` — the original task, its result, and the triggering event.
- `delivery_state` / `delivery_attempts` / `delivery_claim` / `delivery_claimed_at` — delivery tracking for returning results to the origin session.
- `owner_pid` / `owner_started_at` — the process that owns the delegation at any given time.
- `origin_ui_session_id` / `origin_session_id` — the UI-facing and canonical origin session; `origin_session_id` is canonicalised in the store's own DDL so the fresh-install shape matches the delegation tool's lazy schema exactly (schema drift between two databases at the same version broke rebuild/replay pipelines, #94691).

An index on `(delivery_state, completed_at)` supports efficient polling for pending deliveries.

### 3.1.3 `effect_disposition` on messages

The `messages` table carries an `effect_disposition TEXT` column (v21) that tracks the disposition of a tool's effect — for example, whether a tool result was a side effect (e.g. a file written, a command executed) or a direct response (e.g. a query result returned inline). `add_message()` accepts `effect_disposition` as an optional parameter and persists it alongside the message. `get_messages()` returns it in each message dict when present. This metadata is used by downstream consumers to distinguish tool calls that changed the world from those that merely returned data.

### 3.1.4 Compression fallback streak

The `sessions.compression_fallback_streak INTEGER NOT NULL DEFAULT 0` column (v21) persists a per-session count of consecutive compression fallbacks — situations where the LLM compressor fails and the system falls back to the local deletion compressor. `get_compression_fallback_streak(session_id)` reads the current streak (returning 0 for unknown sessions or null values), and `set_compression_fallback_streak(session_id, streak)` writes it back, normalising to a non-negative integer. The streak allows the compressor to make informed decisions about when to stop attempting LLM-based compression and commit to the fallback path. (Related columns: `compression_ineffective_count`, `compression_overload_streak`, `compression_failure_cooldown_until` — together they persist the compressor's budget and cooldown so fresh bindings inherit them.)

### 3.1.5 Row identity, compaction, and the `api_content` sidecar

Three later schema features changed how transcript rows are addressed and replayed:

- **`message_uid`** — every persisted message row carries a durable uid (minted by a trigger even for rows written by older builds). A uid survives compaction: when rows are folded into a summary, the survivor's `absorbed_message_uids` records exactly which uids it subsumes. Tool calls and their results are paired with per-occurrence uids (`tool_call_uid` / `tool_call_uids`), so a rewrite or fold of repeated ids can never unpair a call from its result.
- **Replay digest vs row-addressed resume** — the live in-memory transcript is normally persisted by *digest matching*: the agent sends the current message dicts and the store matches them against durable rows by content digest. When a resume path knows the exact row addresses (`include_row_ids`), it instead persists *row-addressed*: the stored uid wins over whatever the live dict claims, and the digest is not consulted. Repairs and clones follow the same rule — legacy dicts without a digest are treated as row-addressed rewrites that keep the row's identity rather than duplicating it.
- **`api_content`** — a byte-fidelity sidecar storing the *exact* string sent to the API for a user row (what the sanitizer stripped, the surrogate-scrubbed bytes, the wire form). `set_latest_user_api_content()` backfills the newest active user row (preflight compaction), `set_message_api_content()` targets one known durable row, and on restore `api_content` is returned VERBATIM (no sanitize/strip) so a resumed conversation re-sends precisely what the model saw before. `display_kind` / `display_metadata` / `display_identity` / `display_order` are the display-projection counterparts: they give the UI a stable, trigger-maintained identity/order per message that survives in-place compaction.

### 3.2 Write resilience

Because the DB is shared across processes (gateway workers, CLI sessions, cron runners, desktop readers), writes use:

- **WAL mode** with `DELETE` fallback on filesystems that cannot support WAL — the incompatibility markers are `locking protocol` (NFS/SMB/WSL1), `not authorized` (some FUSE mounts), and `disk i/o error` (ZFS corrupts the `-shm` file under concurrent bursts via copy-on-write + mmap). Either failure would silently break everything, so the store falls back to DELETE (readers block on writes) and logs a once-per-process warning.
- **WAL-reset-bug refusal** — SQLite builds in the 3.7.0–3.51.2 range carry the upstream WAL-reset bug (fixed in 3.51.3, backported to 3.50.7 and 3.44.6; see sqlite.org/wal.html#walresetbug). On a vulnerable build `sqlite_support.py` refuses to enable WAL on a non-WAL file and uses DELETE instead — a WAL reset on those builds can discard committed frames. The runtime probe (`hermes_cli/sqlite_runtime.py`) reports the linked SQLite version so installers and doctor can name the problem.
- **Application-level retry with jitter, TIME-based** — `BEGIN IMMEDIATE`, then on `database is locked` sleep a random `20–150 ms`, escalating to `250 ms–1 s` after 2 seconds of contention. Patience is a *time budget*, not an attempt count: `20 s` for routine writes, `60 s` for transcript writes (whose failure aborts the turn), `0.5 s` for observation-only heartbeat/label writes on the response-critical path, and `5 s` for a live compression lease (which is a correctness boundary, not just a busy signal). Attempt-counted budgets destroyed turns on a healthy store; a sibling legitimately holding the lock for seconds is normal (checkpoint at close, VACUUM, recovery).
- **Bounded PASSIVE checkpoints** — a `PRAGMA wal_checkpoint(PASSIVE)` every 50 successful writes keeps the WAL file bounded; `journal_size_limit` is raised to 64 MiB so checkpointed space is actually returned to the filesystem (SQLite's default is unlimited).
- **Bounded FTS merges** — FTS5 `'optimize'` costs 9–18 s per index on a large DB, longer than a writer's patience, so instead a bounded `'merge'` runs every 1,000 writes (capped pages per index, stopping on no-progress).
- **macOS `synchronous=FULL` enforcement** — after any successful WAL activation, `_enforce_macos_synchronous_full()` sets `PRAGMA synchronous=FULL` on macOS. macOS's `fsync()` does *not* guarantee data-on-platter or write-ordering (per Apple's `fsync(2)` man page), so the WAL default of `synchronous=NORMAL` can leave the main DB with half-written btree pages during a checkpoint race with process termination (e.g. launchd shutdown), resulting in `btreeInitPage error 11` corruption. `synchronous=FULL` issues a real `fsync()` on every transaction commit. The companion `_apply_macos_checkpoint_barrier()` enables `checkpoint_fullfsync=1`, which forces an `F_FULLFSYNC` barrier at checkpoint boundaries (where WAL frames land in the main DB). Both functions are no-ops on non-Darwin platforms and are best-effort (never raise).

Two more resource guards protect read-heavy deployments:

- **Read-connection pool** (`persistence/sqlite/_state/readpool.py`) — read-only connections are budgeted: at most 8 alive per database file, 24 per process across all profiles' `state.db`s, and a descriptor-headroom gate yields the pool when the *process* is close to its fd limit (whatever is consuming it — an EMFILE surfaced in an unrelated tool is still an outage). Idle pooled readers keep their permit and are reclaimable across peers on the same path. Past a ceiling, reads degrade to the (shared) writer connection — slower, but never a wedge.
- **PID-namespace-qualified lock holders** (`persistence/sqlite/_state/common.py`, with lock diagnostics in `lockowners.py` / `lockguard.py`) — lock/lease holder rows record a pid plus its PID namespace, so a stale holder is only probed/broken when the recorded pid is actually checkable from this namespace. Without that qualification a container restart can reuse a pid and make a dead holder look alive (or a live one look dead).

Malformed-schema recovery (duplicate `sqlite_master` rows, typically from FTS5 corruption) is handled automatically: `repair_state_db_schema` attempts a `sqlite_master` de-duplication pass, then falls back to dropping and rebuilding the FTS layer while preserving canonical `sessions`/`messages` rows.

### 3.3 Compression lineage

When a conversation exceeds the model’s context threshold, the `ContextCompressor` splits the session: it ends the old session with `end_reason='compression'`, creates a new child session with `parent_session_id` pointing to the old one, and carries the compressed summary forward. The state store treats compression children differently from branch children (`/branch`) and delegate subagent runs — compression children stay hidden in session pickers so the user sees a single logical conversation, while branch children remain visible.

A `compression_locks` table prevents two compressors from racing on the same session ID (e.g. parent agent + background-review fork both deciding to compress simultaneously). Locks expire after 5 minutes (TTL 300 s, refreshable by the owner); a crashed compressor never blocks the session forever. A lock is additionally reclaimed when its holder string identifies a process that is provably dead — checked with PID-namespace awareness (§3.2) so a recycled pid inside a container cannot fake liveness.

`get_compression_lineage()` walks the parent→child chain to reconstruct the full compression lineage for a session. It uses `ancestors` and `seen` sets to detect and break cycles in malformed compression parent/child chains, preventing infinite loops. If a parent or child has already been visited (its ID is in the set), the walk terminates rather than looping forever.

### 3.4 Declarative schema evolution

Column additions are handled by `_reconcile_columns()`, which diffs live tables against the canonical `SCHEMA_SQL` on every startup and `ALTER TABLE ADD COLUMN`s anything missing. Data migrations that transform existing rows still live in a version-gated chain (`SCHEMA_VERSION = 35`). Migrations above the pure-column baseline include the FTS5 storage-version migration (schema v23, which moved `messages_fts` onto the stable projection view and can defer its index rebuild to a background pass) and the `message_uid` backfill, which runs in bounded slices instead of one startup UPDATE over the whole table.

### 3.5 Workspace grouping (`workspace_key()`)

The top-level `workspace_key(row)` function returns a session's workspace grouping key: its `git_repo_root` when known, else its `cwd`. Branch is deliberately excluded so checking out a new branch doesn't fragment a workspace's session history. Returns `None` for cwd-less (unbound) sessions. Both fields are already recorded on the `sessions` row — this function just picks the coarser identity for grouping and filtering.

### 3.6 Session recovery (recoverable end reasons)

`find_latest_gateway_session_for_peer()` (used by `recover_session_for_session_key()`) treats a set of end reasons as *recoverable* — a session ended this way can be resumed rather than orphaned. The set (`_RECOVERABLE_END_REASONS` in `persistence/sqlite/_state/common.py`) is currently `agent_close`, `ws_orphan_reap`, `superseded_by_resume`, and `startup_orphan_reap`. `ws_orphan_reap` dates from the dashboard-viewer-disconnect bug (#60609) that left gateway sessions silently abandoned; `superseded_by_resume` marks a session another process resumed over (the old holder must not keep writing); `startup_orphan_reap` is the dead-gateway sweep that consults `gateway_heartbeats` (§3.1) so idle-but-live backends are not reaped on a shared `state.db`. Recovery is also profile-fenced: a session cannot be recovered outside its owning profile.

### 3.7 Session import

The `import_sessions(sessions)` method imports sessions exported by `export_session()` or `export_all()`. It enforces bounded batch limits to prevent abuse or accidental overload:

| Limit | Value |
|---|---|
| `_IMPORT_MAX_SESSIONS` | 500 |
| `_IMPORT_MAX_MESSAGES_PER_SESSION` | 10,000 |
| `_IMPORT_MAX_TOTAL_MESSAGES` | 50,000 |
| `_IMPORT_MAX_SESSION_BYTES` | 5 MB |
| `_IMPORT_MAX_TOTAL_BYTES` | 25 MB |

The method validates each session payload (type-checking, JSON serialisability, size limits, duplicate ID detection), normalises text fields, and parses `model_config` as JSON. Existing session IDs are skipped. Imported child sessions keep their `parent_session_id` only when the parent already exists in the database or is included in the same import payload; otherwise the child is detached (parent set to `NULL`) so partial imports don't fail foreign-key validation.

Live runtime state is intentionally reset on import: gateway routing, handoff state, and rewind state are cleared. This restores conversation history, not ownership of a live channel or process. The method returns a summary dict with `ok`, `imported`, `skipped`, `detached`, and `errors` keys.

---

## 4. Session Search: Zero-LLM Recall (`tools/session_search_tool.py`)

The `session_search` tool is the agent’s primary long-term recall surface. It operates entirely on `state.db` via the FTS5 index — no auxiliary LLM calls, no summarization, no embeddings.

### 4.1 Five calling shapes

The tool infers its mode from the arguments rather than an explicit mode parameter:

1. **DISCOVERY** — `query="…"`  
   Runs FTS5, deduplicates hits by session lineage root, and returns up to `limit` sessions. Each result carries:
   - `snippet` — FTS5-highlighted excerpt (`>>>match<<<`).
   - `bookend_start` — first 3 user/assistant messages (the goal / kickoff).
   - `messages` — ±5 messages around the anchor hit.
   - `bookend_end` — last 3 user/assistant messages (the resolution).
   - `match_message_id`, `messages_before`, `messages_after`.

   A session **title** that matches the query also surfaces as a discovery entry (hydrated with the same caps as FTS hits), and discovery honours `after`/`before` time bounds and `exclude_session_ids`. Compaction handoff summaries are excluded from bookends so a compressed session's bookend reads as the real kickoff/resolution.

2. **SCROLL** — `session_id` + `around_message_id`  
   Returns a ±`window` slice centred on the anchor. No FTS5, no bookends. The caller scrolls forward/backward by re-anchoring on the last/first message ID of the returned window.

3. **READ** — `session_id` only (no anchor)  
   Dumps the whole session: first 20 + last 10 messages for large sessions, with a pointer to scroll the middle.

4. **SEARCH-IN-SESSION** — `query` + `session_id`
   Runs FTS5 scoped to that session instead of across the store. This is the follow-up shape after discovery identifies the right session but not the exact message; it returns the same message/anchor fields and can then be scrolled.

5. **BROWSE** — no arguments
   Lists recent sessions with titles, previews, timestamps, and message counts.

### 4.2 FTS5 query syntax

The tool exposes FTS5 raw syntax to the model:

- **AND** is the default — `docker deployment` means both words must appear.
- **OR** — `alpha OR beta OR gamma`.
- **Phrases** — `"exact phrase"`.
- **Boolean** — `python NOT java`.
- **Prefix** — `deploy*`.

CJK queries are routed automatically:

- 3+ CJK characters per non-operator token → `messages_fts_trigram` (substring matching with ranking).
- 1–2 CJK characters → `LIKE` substring fallback (trigram needs ≥9 bytes).

Role filtering defaults to `user,assistant` so tool-output noise is excluded from recall unless explicitly requested.

### 4.3 Cross-profile reads

The tool accepts a `profile` argument for read-only access to another profile's store (the SQLite backend opens it `mode=ro`, safe on a live DB). Profiles are isolation islands: a *bare* session id never falls through to a scan of every other profile's DB — that scan returned another profile's full transcript to any caller holding an id (#106761), so it was removed. A miss in the current profile returns an error with the exact remediation: pass `profile=<name>` or use the `@session:<profile>/<id>` link syntax the tool renders in its own output. In a multiplexed gateway, cross-profile reads are also **confined by tenant**: secondary profiles may read only their own store, while the root profile retains cross-profile reads so its links resolve.

---

## 5. Pluggable Memory Providers (`agent/memory_provider.py`, `agent/memory_manager.py`, `plugins/memory/`)

The provider landscape was restructured: providers that used to ship in-tree — Honcho, Mem0, Supermemory, Hindsight — have **left core** and now install from the plugin catalog (see §5.6). The bundled `plugins/memory/` directory currently contains **Byterover**, **Holographic**, **OpenViking**, and **RetainDB**, plus `config_schema.py` and `query_rewrite.py` helpers. Any user-installed plugin implementing the `MemoryProvider` ABC is equally usable.

### Holographic Memory FTS5 Sanitizer

The Holographic memory provider applies an FTS5 query sanitizer to its fact-recall queries, preventing malformed FTS5 syntax from causing search failures. This mirrors the same sanitization logic used by `session_search`.

### Holographic compaction-summary harvesting

Holographic's end-of-session fact extraction (`on_session_end`) is compaction-aware. Compaction handoff summaries arrive as `role="user"` rows and would otherwise be stored as if the user had asserted them; the provider skips any message the compressor generated (`is_compaction_summary_message`). Merge-into-tail rows hold genuine prior user text *before* `_MERGED_SUMMARY_DELIMITER` and the summary after it, so the provider harvests only the pre-delimiter segment — genuine user content is never lost, and the compactor's own output is never ingested as a fact.

### 5.1 The one-external-provider rule

To prevent tool-schema bloat and conflicting backends, `MemoryManager` enforces a hard limit: **only one external provider may be registered at a time**.

```python
# In MemoryManager.add_provider()
if not is_builtin and self._has_external:
    logger.warning(
        "Rejected memory provider '%s' — external provider '%s' is already "
        "registered. Only one external memory provider is allowed at a time.",
        provider.name, existing,
    )
    return
```

The builtin provider (name `"builtin"`) is always accepted; external providers are selected via `memory.provider` in `config.yaml`.

### 5.2 MemoryProvider ABC

```
MemoryProvider (ABC)
  ├── name: str                                        (abstract property)
  ├── is_available() -> bool                           (abstract)
  ├── initialize(session_id, **kwargs)                 (abstract)
  ├── system_prompt_block() -> str        (static prompt text)
  ├── prefetch(query, *, session_id="") -> str
  ├── queue_prefetch(query, *, session_id="")
  ├── recall_status() -> Optional[RecallStatus]
  ├── sync_turn(user_content, assistant_content, *, session_id, messages, turn_author=None)
  ├── get_tool_schemas() -> List[Dict]                 (abstract)
  ├── handle_tool_call(tool_name, args, **kwargs) -> str
  ├── shutdown()
  └── optional hooks:
      ├── on_turn_start(turn_number, message, **kwargs)
      ├── identity_signature() -> Dict
      ├── on_session_end(messages)
      ├── on_session_switch(new_session_id, *, parent_session_id, reset, rewound)
      ├── on_pre_compress(messages) -> str
      ├── on_delegation(task, result, *, child_session_id)
      ├── get_config_schema() / save_config(values, hermes_home)
      ├── on_memory_write(action, target, content, metadata)
      ├── on_profile_created(profile_name, hermes_home)
      ├── on_profile_renamed(old_name, new_name, hermes_home)
      ├── read_config_fields(hermes_home) / write_config_fields(values, hermes_home)
      └── backup_paths() -> List[str]
```

- `initialize()` receives `hermes_home` (profile-scoped storage; never hardcode `~/.hermes`), `platform`, `agent_context` (`primary` | `subagent` | `cron` | `flush` — providers should skip writes for non-primary contexts), `agent_identity`, `agent_workspace`, `user_id`, `user_id_alt`, `parent_session_id`, and other runtime context so providers can scope their storage correctly.
- `sync_turn()` is called after every completed turn to persist the exchange. The manager strips skill-scaffolding text before forwarding so providers don’t ingest prompt-injection artifacts, and sends `turn_author` (`{"id", "name", "is_bot"}`) to providers whose signature accepts it — a shared gateway session carries several participants, so a provider keying durable state on identity must read it per turn.
- `prefetch()` runs before the next API call, returning context text to inject into the user-visible turn. Results from all providers are merged and wrapped in `<memory-context>` fences with a system note instructing the model to treat the content as authoritative reference data. When `memory.prefetch_spill_enabled` is on, oversized external-prefetch results are spilled to disk like plugin hook output (`agent/hook_output_spill.py`) so one provider cannot inflate the prompt prefix (the opt-in defaults to false); an external provider's prefetch is additionally bounded by a timeout (`_EXTERNAL_PREFETCH_TIMEOUT_S`, 8 s).
- `queue_prefetch()` triggers a background recall immediately after the turn, so the next `prefetch()` can return a cache hit. The whole pipeline is gated by `is_trivial_prompt()`: empty input, slash commands, and bare greetings/acknowledgements skip recall entirely — a round-trip saved, and stale context kept from derailing one-word replies.
- `recall_status()` feeds the deterministic recall indicator (`MemoryManager.describe_recall()`), the `🧠 Provider — recalled N memories` line rendered right after prefetch so the user sees memory was used even if the model is silent.
- Background provider work must run under the *caller's* contextvars (`ctx_bound` / `spawn_context_thread` in `agent/memory_provider.py`): profile isolation is a ContextVar-scoped `HERMES_HOME` override, and a worker thread started with an empty context silently lands on the default profile or fails closed on secrets.

### 5.3 MemoryManager orchestration

`MemoryManager` is the single integration point in `run_agent.py`:

```python
self._memory_manager = MemoryManager()
self._memory_manager.add_provider(plugin_provider)   # optional external

# System prompt
prompt_parts.append(self._memory_manager.build_system_prompt())

# Pre-turn
context = self._memory_manager.prefetch_all(user_message)

# Post-turn
self._memory_manager.sync_all(user_msg, assistant_response)
self._memory_manager.queue_prefetch_all(user_msg)
```

**Failure isolation** — a provider throwing an exception is caught, logged, and skipped. One broken backend never blocks another. A separate **stuck-call gate** (`_StuckCallGate`) tracks background provider calls that have been in flight past the stall window; after too many pile up, the manager skips further sync/prefetch calls for that provider until a probe succeeds, so a wedged backend cannot pin one thread per fresh manager.

**Egress scrubbing** — provider-bound text is passed through the redactor regardless of the user's `security.redact_secrets` setting: an external memory provider is an egress boundary, so secrets in a transcript must not leave the process merely because local display redaction was turned off.

**Serialized session boundaries** — `commit_session_boundary_async()` submits `on_session_end()` and the subsequent `on_session_switch()` as one task on the manager's single background worker. The provider-side LLM extraction finishes before the provider rebinds to the new session, without blocking `/new` on the network round-trip; `claim_teardown()` / `release_soft()` ensure shutdown and cache-eviction paths do not call `shutdown()` twice.

**Background sync** — `sync_all` and `queue_prefetch_all` dispatch work to a single-worker `ThreadPoolExecutor` (created lazily) so a wedged daemon cannot stall the turn-completion path. The executor is serialised (max_workers=1) so turn N is guaranteed to land before turn N+1 in the provider’s store.

**Draining on exit** — `shutdown_all()` first gives the queued FIFO work a bounded chance (`_SYNC_DRAIN_TIMEOUT_S`, 5 seconds: the executor is shut down with `wait=False` and the tracked futures are waited on, so a single worker completing the last task proves every earlier task ran), then abandons explicitly. Timed-out futures are cancelled where possible and the drain outcome — `abandoned_writes`, `abandoned_prefetches`, `active_tasks` — is exposed on `shutdown_drain_state` for telemetry, so a shutdown either proves the final turn persisted or *says* what it dropped. Providers are then shut down in reverse registration order.

**Bounded recall** — an external provider's `prefetch()` runs on a dedicated thread with an 8-second timeout rather than inline; a hung backend yields an empty context after 8 s instead of stalling the turn.

### 5.4 Tool injection

Providers may expose their own tools (e.g. the bundled Holographic provider's `fact_*` tools, or an OpenViking retrieval tool). `MemoryManager.get_all_tool_schemas()` collects schemas from all registered providers and injects them into the agent’s tool surface via `inject_memory_provider_tools()`. Reserved core tool names are checked against `_HERMES_CORE_TOOLS` at *registration* (not just at injection): a shadowing name is ignored at the door so it never enters the routing table — builtins always win. Whether provider tools are exposed at all is also gated by the active toolsets (`memory_provider_tools_enabled()`).

### 5.5 Provider discovery (`plugins/memory/__init__.py`)

Discovery scans, in precedence order:

1. **Bundled** — `plugins/memory/<name>/` (in-repo providers).
2. **User-installed** — `$HERMES_HOME/plugins/<name>/` (standalone repos).
3. **Project-local** — `./.hermes/plugins/<name>/` (opt-in via `HERMES_ENABLE_PROJECT_PLUGINS` — a repo you merely `cd` into must not offer a memory backend).
4. **Entry points** — the `hermes_agent.memory_providers` group.

Bundled providers take precedence on name collision — the *reverse* of PluginManager's later-source-wins rule, and deliberately so: a provider is activated by name (`memory.provider`, one at a time), so a directory dropped into the working tree must never shadow a shipped provider. A user-installed provider is imported under a synthetic namespace (`_hermes_user_memory.<name>__source_<digest>`) so its package tree and relative imports can't collide with a bundled one. Candidate directories are screened cheaply (does `__init__.py` mention the provider contract?), then verified by *parsing* (never importing) the package's top-level modules for a `register_memory_provider(...)` call or a `MemoryProvider` subclass. The active provider is loaded by `load_memory_provider(configured_name)` and registered with `MemoryManager.add_provider()`; registering a memory provider also retracts/re-scopes its skills per Hermes home.

> **Policy (May 2026):** the set of in-tree memory providers is closed. New backends must ship as standalone plugin repos that implement the same `MemoryProvider` ABC and register through the same discovery path.

### 5.6 Providers leaving core: catalog migration (`hermes_cli/memory_provider_migration.py`)

The closure policy was put into effect: Honcho, Mem0, Supermemory, and Hindsight were removed from the bundled tree and moved to the plugin catalog (Byterover, OpenViking, RetainDB, Holographic are still bundled but are on the same list for migration purposes). A configured provider whose code can no longer be found must never silently become "no memory", so two hooks migrate users:

- **`hermes update`** — `migrate_all_homes()` walks every profile home sharing the venv, groups homes by provider and consent, and installs the catalog entry at its reviewed pin through the normal plugin install path (kill list, dependency constraints, enable) — never a custom source. Homes missing the same provider share one set of dependency answers.
- **Agent init** — `recover_at_startup()` fires when the configured provider resolves nowhere, once per process per home. It cannot answer a dependency prompt, so it installs only with consent: a provider that shipped in core carries the consent its built-in had; anything else just gets pointed at `hermes plugins install <name>`.

Every outcome — installed, refused, failed, absent from the catalog — reaches the user (terminal, Desktop, chat platform), never only `agent.log`: a provider that silently stays missing is lost memory. The same helpers back `doctor`, `memory status`, and `hermes memory setup`, which print the one command that fixes a missing provider.

### 5.7 Context fencing

Provider output that reaches the UI must not leak raw `<memory-context>` tags or injected system notes. `MemoryManager` handles this in two ways:

- **One-shot scrubbing** — `sanitize_context()` strips fence tags, pre-wrapped context blocks, and system-note lines from provider output using compiled regexes.
- **Streaming scrubbing** — `StreamingContextScrubber` maintains a small state machine across streaming deltas so that a `<memory-context>` opened in one chunk and closed in a later chunk is fully suppressed. Partial-tag tails are held back in an internal buffer and either discarded or emitted on `flush()`.

### 5.8 Skill-scaffolding stripping

When the user invokes a `/skill` or `/bundle`, Hermes expands the turn into a model-facing message embedding the entire skill body. Feeding that verbatim to memory providers would pollute their stores with prompt scaffolding. `MemoryManager._strip_skill_scaffolding()` extracts just the user’s actual instruction before passing it to `prefetch_all` and `sync_all`. This stripping is applied to **all** providers, not just a single provider — it is a universal preprocessing step.

---

## 6. The Auxiliary Client (`agent/auxiliary_client.py`)

While not strictly part of the memory subsystem, the auxiliary client is the bridge that memory providers (and session compression, title generation, web extraction, vision analysis) use when they need a side LLM call. It provides a single resolution chain so every consumer picks up the best available backend without duplicating fallback logic.

The full picture — resolution order, the recovery ladder, transport adapters, per-task overrides — lives in §11 below; the essentials:

- Resolution in auto mode starts at the user's main provider + model, then walks OpenRouter → Nous Portal → custom endpoints → native Anthropic → direct API-key providers; vision tasks skip providers without image support.
- HTTP 402 / credit-related errors fall through to the next candidate automatically (`call_llm()`), so an exhausted OpenRouter balance doesn't kill compression when another provider is available.
- Per-task overrides live in `config.yaml` under `auxiliary:` (e.g. `auxiliary.compression.provider`, `auxiliary.vision.model`).

---

## 7. What Gets Saved, and Where

| Data | Destination | Trigger | Notes |
|---|---|---|---|
| Curated memory entries (`add`/`patch`/`remove`/`batch`) | `MEMORY.md`, `USER.md` | Tool call | Atomic temp-file + rename; batch is all-or-nothing |
| Full message history | `state.db` → `messages` | Every turn | Includes tool_calls JSON, reasoning fields |
| Session metadata (model, tokens, cost, title) | `state.db` → `sessions` | Session start / end / compression | `update_token_counts` increments per API call |
| Per-model usage attribution | `state.db` → `session_model_usage` | Every API call (incremental) | Per-call deltas keyed by `(session_id, model, provider)`; fixes mid-session `/model` switch attribution |
| FTS5 index | `messages_fts`, `messages_fts_trigram` | Triggered on INSERT/UPDATE/DELETE (gated by the rebuild-progress predicate) | External-content over the `messages_fts_src` projection; rebuilt on schema migration |
| Byte-fidelity API view of a user turn | `state.db` → `messages.api_content` | Backfilled at preflight compaction / known-row backfill | Restored VERBATIM so resume re-sends exactly what the model saw |
| Turn to external provider | Provider backend | End of turn (`sync_all`) | Background ThreadPool; skill scaffolding stripped |
| Prefetch context for next turn | Provider backend | End of turn (`queue_prefetch`) | Cached, consumed by `prefetch()` on next turn |
| End-of-session extraction | Provider backend | Session boundary (`on_session_end`) | Full message list passed; not per-turn |
| Subagent delegation observation | Parent provider | Delegate tool result | Task + result forwarded via `on_delegation` |
| Built-in memory writes | External provider mirror | `memory_tool` mutation | `on_memory_write(action, target, content, metadata)` |

### 7.1 What external providers receive

- **Turn sync**: `user_text` (stripped of skill scaffolding), `assistant_text`, `session_id`, and optionally the full `messages` list (OpenAI-style conversation history as of the completed turn, including tool calls and tool results). Provider-bound copies are redacted even when local display redaction is disabled (see §5.3).
- **Prefetch**: the cleaned user query; providers return arbitrary text that the manager wraps in `<memory-context>` fences.
- **Session end**: the full `messages` list for end-of-session summarization or fact extraction.
- **Session switch**: fired on `/resume`, `/branch`, `/reset`, `/new`, and context compression. Providers update cached per-session state (document IDs, turn counters) so subsequent writes land in the correct session record.
- **Pre-compress**: providers may extract insights from messages about to be summarized; extracted text is included in the compression summary prompt so the compressor preserves provider-relevant facts.

---

## 8. Security Boundaries

The memory system sits at the intersection of prompt injection and data exfiltration risk. Several hard boundaries protect it:

1. **Threat-pattern scanning** (`approval/threat_patterns.py`) — `"strict"` scope on memory writes catches promptware, SSH backdoors, credential exfil patterns, and exfiltration URLs. Matched entries are blocked from the tool and replaced with `[BLOCKED: …]` placeholders in the system-prompt snapshot.

2. **Prompt-cache stability** — because the system-prompt snapshot is frozen at session start, a poisoned memory entry cannot retroactively alter past turns. It only affects new sessions, and only if the user does not notice and remove it via `memory(action=read)` + `remove`.

3. **Tool-schema isolation** — `MemoryManager` rejects provider tools that shadow reserved core names (`clarify`, `delegate_task`, etc.), preventing a malicious or buggy provider from intercepting critical agent operations.

4. **Context fencing** — `sanitize_context()` and `StreamingContextScrubber` prevent provider output from leaking raw `<memory-context>` tags or system notes into the user-visible stream, which could be used to trick the model or downstream UI into treating injected text as privileged memory.

5. **Drift detection** — `MemoryStore._detect_external_drift()` catches non-tool writes (patch tool, manual edit, concurrent session) and refuses to overwrite them, preventing silent data loss.

6. **Egress redaction** — provider-bound payloads are redacted even when `security.redact_secrets` is false; the external provider is not allowed to become a secret exfiltration path.

---

## 10. Lifecycle Diagram

The diagram below shows the system prompt as a **static header** above the loop (it is assembled once at startup and never modified mid-session), and the **per-turn flow** as a cycle that includes the internal tool-call sub-loop.

```
┌──────────────────────────────────────────────────────────────────────┐
│  SYSTEM PROMPT (assembled once at startup — frozen for the session) │
│  · identity, date/time, tool schemas                               │
│  · MEMORY.md / USER.md snapshot                                    │
└──────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         PER-TURN LOOP                                │
│                                                                      │
│   ┌─────────────┐                                                    │
│   │  prefetch   │ ← warmed by queue_prefetch from PREVIOUS turn      │
│   │  external   │                                                    │
│   │  memory     │                                                    │
│   └──────┬──────┘                                                    │
│          ▼                                                           │
│   inject <memory-context> into user message                        │
│          │                                                           │
│          ▼                                                           │
│   ┌─────────────────────────────┐                                    │
│   │       USER MESSAGE          │                                    │
│   └─────────────┬───────────────┘                                    │
│                 │                                                      │
│                 ▼                                                      │
│   ┌──────────────────────────────────────────────────────────────┐  │
│   │              TOOL-CALL SUB-LOOP (within one turn)            │  │
│   │                                                              │  │
│   │   ┌─────────┐                                               │  │
│   │   │  LLM    │───► generates assistant message               │  │
│   │   │generate │     (may contain tool_calls[])                │  │
│   │   └────┬────┘                                               │  │
│   │        │                                                      │  │
│   │        ▼                                                      │  │
│   │   tool_calls present?                                         │  │
│   │        │                                                      │  │
│   │    YES ▼                                                      │  │
│   │   execute tool(s) ──► append results ──► back to LLM        │  │
│   │        │                                    generate          │  │
│   │        └────────────────────────────┐                       │  │
│   │                                       │  (repeat)           │  │
│   │    NO  ▼                              │                       │  │
│   │   final assistant text ───────────────┘                       │  │
│   │                                                               │  │
│   └──────────────────────┬────────────────────────────────────────┘  │
│                          │                                            │
│                          ▼                                            │
│   ┌──────────────────────────────────────────────────────────────┐   │
│   │  FINALISE TURN                                                │   │
│   │  · append user + assistant messages to the session store     │   │
│   │  · sync_all(user, assistant) ─────► background executor       │   │
│   │  · queue_prefetch(user) ─────────► background executor       │   │
│   │    (warms cache for NEXT turn)                                │   │
│   └──────────────────────┬───────────────────────────────────────┘   │
│                          │                                            │
│                          └───────────────────────────────────────────►│
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

Other lifecycle events (outside the hot turn path):
· on_turn_start(turn#, msg)               — optional provider hook
· on_pre_compress(messages) ──► compress ──► on_session_switch(...)
· on_session_end(messages) / shutdown_all() — on /reset, /new, exit
```

### Tool-call sub-loop

Inside a single user-visible turn, the LLM may request zero or more tool calls. When tool calls are present:

1. The agent **pauses completion generation**.
2. It **executes every tool call** in the `tool_calls` array (some in parallel if safe, some serialised if stateful).
3. It appends each result back to the conversation history as a `role="tool"` or tool-result message (encoding varies by API provider — OpenAI Chat Completions, Anthropic Messages, or Codex Responses).
4. It sends the **expanded message list** back to the LLM for another completion.
5. This repeats until the assistant returns a message with no `tool_calls`, or the safety iteration cap is reached.

The user sees the final assistant text only after this sub-loop terminates. Tool-call iterations are not billed or logged as separate turns; they are internal assistant-generation passes within the same turn boundary.

### Why this matters for caching

The system prompt is frozen and identical on every API request, so providers with prefix caching (OpenAI, Anthropic, DeepSeek) serve it from cache. The growing portion is the `user` + `assistant` + `tool_result` pairs. Because the system prompt never moves, grows, or changes, the cache key remains stable for the session lifetime.

---

## 10b. Testing Philosophy

The Hermes codebase treats memory-related tests as integration-critical:

- **E2E state DB tests** (`tests/hermes_state/`) exercise real SQLite operations against temp databases, including FTS5 queries, CJK fallback, malformed-schema recovery, WAL fallback and cross-VM WAL refusal, the read pool, and compression-lock races.
- **Memory provider contract tests** (`tests/agent/test_memory_provider.py`) verify the `MemoryManager` fan-out, tool-name conflict rejection, skill-scaffolding stripping, metadata mode negotiation, and background sync serialization.
- **Session search tests** (`tests/tools/test_session_search.py`) validate the five calling shapes, cross-profile resolution and confinement, lineage deduplication, and scroll anchoring.
- **Write-approval tests** (`tests/tools/test_write_approval.py`) gate memory mutations inline and via staging.

No mock is substituted for real SQLite or real `ThreadPoolExecutor` behavior in tests that assert ordering, locking, or schema migration correctness.

---

## 11. The Auxiliary Client: LLM Side Tasks for Memory Work

Many memory operations need a side LLM call: compressing conversation context before storing it, generating session titles, extracting structured facts from a long transcript, or summarising an entire session for an external provider. Rather than letting each subsystem invent its own client construction and fallback logic, Hermes centralises this in `agent/auxiliary_client.py`.

### 11.1 Design goals

- **Single resolution chain** — every consumer (context compression, session search title generation, web extraction, vision analysis, browser vision, memory flush) picks up the best available backend without duplicating fallback logic.
- **Credit-exhaustion resilience** — when a provider returns HTTP 402 or a credit-related error, `call_llm()` walks to the next candidate automatically.
- **Recovery ladder** — retries are a structured ladder of named rungs, not ad-hoc retry code: parameter-strip rungs (drop `temperature`, drop `max_tokens` — a reasoning-strip retry can 400 on temperature, so parameter rungs chain in any order), then credential rungs (auth / payment / rate-limit errors), then a provider-fallback rung with an ordered (predicate, reason) classification — a payment-flavoured 429 reads as "payment error", not "rate limit" — plus timeout/connection and status-less structured-provider-error rungs. A per-fallback-entry `timeout` replaces deadline inheritance: a fallback previously inherited the primary's exact deadline, killing healthy-but-slower fallbacks (#62452).
- **Lazy openai import** — the module does not import the OpenAI SDK at top level (it costs ~240 ms cold). Instead it exposes `_OpenAIProxy`, a lazy proxy that loads the real class on the first `OpenAI(...)` invocation.
- **Temperature and compaction overrides** — certain models have strict server-side contracts. The client returns `OMIT_TEMPERATURE` for models whose gateways manage temperature internally (Kimi/Moonshot, OpenAI reasoning families) and clamps Arcee Trinity Large Thinking to `0.5`. It also raises the context-compression threshold to `0.85` for the 272K-capped Codex GPT-5.x family (prefix-matched so `-pro` and dated snapshots track it) because the backend caps the effective window, making the default 50% trigger wastefully early.

### 11.2 Resolution order (auto mode)

For **text** tasks:
1. User’s main provider + main model
2. OpenRouter (`OPENROUTER_API_KEY`)
3. Nous Portal (`~/.hermes/auth.json` active provider)
4. Custom endpoint (`base_url` + `OPENAI_API_KEY`)
5. Native Anthropic
6. Direct API-key providers (z.ai/GLM, Kimi/Moonshot, MiniMax, …)

For **vision/multimodal** tasks the order is similar but skips providers without vision support (e.g. Kimi Coding Plan routes, which have no image input capability).

Per-task overrides live in `config.yaml` under the `auxiliary:` section (e.g. `auxiliary.compression.provider`, `auxiliary.vision.model`). Plugins can also contribute aux slots: a plugin-declared slot is read at call time and, unless the user pins a value, *inherits* from its base slot — and a plugin slot that inherits the main key only borrows it on the identical origin, so a plugin can't silently exfiltrate the user's primary credential to a different endpoint.

Plugin hooks `pre_auxiliary_call` / `post_auxiliary_call` fire once per physical provider attempt around every auxiliary LLM call, giving plugins observability and veto points without touching the resolution chain.

### 11.3 Transport adapters

The auxiliary client wraps several non-`chat.completions` backends behind the standard surface so consumers never learn the transport shape:

- **Codex** (`chatgpt.com/backend-api/codex`) speaks the OpenAI **Responses** API. `_CodexCompletionsAdapter` translates `chat.completions.create(messages=[...])` into `responses.create(...)`, using the shared `_chat_messages_to_responses_input()` converter from `agent/codex_responses_adapter.py` so tool history is encoded identically to the main agent transport. A total-timeout timer closes the client and evicts the cached instance on expiry, preventing a dead Responses stream from hanging the CLI indefinitely. Both sync and async surfaces are wrapped (`CodexAuxiliaryClient` / `AsyncCodexAuxiliaryClient`). Response normalization is route-aware: completion status and phase are preserved, an unfinished non-server-side item is treated as a partial, and leak-like text that only reached the model via `output_text` is rescued rather than dropped.
- **Anthropic** — `_AnthropicCompletionsAdapter` + `AnthropicAuxiliaryClient` / `AsyncAnthropicAuxiliaryClient` speak the Messages API for native Anthropic routes.
- **Bedrock** — `_BedrockCompletionsAdapter` + `BedrockAuxiliaryClient` / `AsyncBedrockAuxiliaryClient` route GPT-6-family and prefixed OpenAI inference profiles through AWS Bedrock with their 1M-window sizing.

### 11.4 Portal attribution

Calls through Nous Portal carry `extra_body={"tags": [...]}` for product attribution. The tags are computed at call time (not cached at import) so a hot-reloaded version string is reflected without restarting long-running processes.

### 11.5 Why this matters for memory

External memory providers that do summarisation or fact extraction rely on the auxiliary client for their heavy lifting. By centralising the client, Hermes guarantees that a memory provider never accidentally:
- Burns the user’s main-model credits on a side task.
- Deadlocks because the chosen backend is offline.
- Sends mismatched temperature / context-window settings to a provider with strict server-side rules.

---

## 12. Detailed Data Flow: A Complete Turn

Tracing a single non-interrupted turn from user input to persisted memory clarifies how the layers interact.

```
User sends message "remind me about the docker refactor we discussed"
    │
    ▼
┌────────────────────────────────────────────────────────────────┐
│  1.  Agent receives message                                    │
│      run_conversation() begins                                   │
└────────────────┬───────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────────────┐
│  2.  MemoryManager.prefetch_all(query)                         │
│      • Strips skill scaffolding                                  │
│      • Fan-out to every registered provider                      │
│      • External provider returns cached recall (or empty)        │
│      • Manager merges results, wraps in <memory-context>         │
│      • Injected into the prompt just before the user message     │
└────────────────┬───────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────────────┐
│  3.  LLM turn executes                                           │
│      • System prompt (frozen snapshot incl. MEMORY.md)         │
│      • <memory-context> block from prefetch                      │
│      • User message                                              │
│      • Assistant response (+ possible tool calls)                │
└────────────────┬───────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────────────┐
│  4.  Turn finalises successfully (not interrupted)               │
│      _sync_external_memory_for_turn() fires                     │
│      • Flattens multimodal user msg to plain text (sep="\n")   │
│      • Flattens assistant response likewise                      │
│      • Calls MemoryManager.sync_all(user_text, response_text)  │
│      • Background executor serialises per-provider sync_turn() │
│      • Calls MemoryManager.queue_prefetch_all(user_text)       │
│      • Background executor warms next-turn recall               │
└────────────────┬───────────────────────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────────────────────┐
│  5.  Session store persists the turn                           │
│      • append_message() inserts user + assistant rows           │
│      • update_token_counts() increments input/output tokens     │
│      • FTS5 triggers auto-update messages_fts + trigram indexes │
└────────────────────────────────────────────────────────────────┘
```

If the turn is **interrupted** (Ctrl-C, timeout, reset), steps 4 and 5 are skipped entirely for external memory — interrupted state is not durable conversational truth. The session DB still retains the partial messages (they are already in the hot transcript), but they are marked with `active=0` on rewind.

---

## 13. Session Management Boundaries

Sessions in Hermes are not monolithic. Three kinds of lineage split the conversation state:

| Split kind | Trigger | Visibility | State preservation |
|---|---|---|---|
| **Compression** | Context window threshold reached | Hidden child; user sees continuous lineage | Old session ended, child carries summary forward |
| **Branch** | `/branch` command | Visible sibling | Forks from a point in time; both branches remain browsable |
| **Delegate subagent** | `delegate_task` tool | Hidden child (orphan-on-delete) | Subagent runs with `skip_memory=True`; parent observes via `on_delegation` |

The session store records `parent_session_id` on every row. Child sessions created **after** the parent ended with `end_reason='compression'` are considered compression continuations; those created while the parent is still live are either branches or delegate runs. The `_LISTABLE_CHILD_SQL` predicate uses both the `_branched_from` JSON marker and the legacy `end_reason='branched'` heuristic to decide which children surface in session pickers.

When a session is **deleted** (e.g. `/delete` or prune), delegate subagent runs are cascade-deleted via the `_delegate_from` marker, while branch children are preserved. Orphaned untagged children (older sessions with no title and ≤25 messages that contain tool rows) are also left alone because they might be subagent runs whose parent was already deleted.

Gateway session recovery via `find_latest_gateway_session_for_peer()` treats `agent_close`, `ws_orphan_reap`, `superseded_by_resume`, and `startup_orphan_reap` as recoverable — sessions ended by these reasons can be resumed rather than orphaned (§3.6). The `ws_orphan_reap` reason (from dashboard viewer disconnect bugs, fixed in #60609) was previously unrecoverable, leaving gateway sessions silently abandoned after a viewer disconnect.

---

## 14. Cron, Gateway, and Non-CLI Memory Behaviour

Different agent contexts treat memory differently:

- **CLI foreground** — full memory stack active: `MemoryStore`, the session store, external provider, inline write-approval prompts.
- **CLI background / script** — same stack, but write-approval stages instead of prompting inline.
- **Gateway** (Telegram, Discord, Slack, …) — `MemoryStore` and the session store are active; external provider receives `platform`, `user_id`, `chat_id`, etc. for per-user/per-chat scoping. Cron jobs pass `skip_memory=True` by default because system-prompt scaffolding would corrupt user representations.
- **TUI / Desktop** — the session store is read-only on the sidebar; memory mutations happen through the CLI backend.
- **Subagent** — created with `skip_memory=True`; has no `MemoryStore` and no external provider session. The parent’s provider gets the task + result via `on_delegation()` so the parent still learns from delegated work.

---

## 15. Performance Characteristics

| Operation | Latency | Bottleneck |
|---|---|---|
| `MemoryStore.load_from_disk()` | ~1–5 ms | File read + split by `§` |
| `MemoryStore.add()` | ~5–20 ms | File lock + temp write + atomic rename |
| Store `append_message()` | ~1–5 ms | SQLite WAL write + trigger fire |
| Store `search_messages()` | ~10–50 ms | FTS5 MATCH + JOIN to sessions |
| Store `get_anchored_view()` | ~5–20 ms | Two indexed range scans |
| `MemoryManager.prefetch_all()` | ~0–5 ms | Cached result from last `queue_prefetch` |
| `MemoryManager.sync_all()` (hot path) | ~0 ms | Returns immediately; work queued to background thread |
| External provider `sync_turn()` | 50 ms – 5 s | Network RTT + provider indexing latency |
| External provider `prefetch()` | 50 ms – 2 s | Same; result cached for next turn |

The agent is designed so that the external provider, which is by far the slowest component, never blocks the user-facing turn path. Even a provider that takes 298 seconds to fail (observed with a misconfigured Hindsight daemon) only fills the background executor queue; the user sees their response instantly and the failure is logged.

---

## 16. Failure Modes and Recovery

| Symptom | Likely cause | Automatic recovery |
|---|---|---|
| Session DB not available | NFS/SMB/ZFS/FUSE filesystem blocking WAL | Falls back to `journal_mode=DELETE`; logs one warning per process |
| WAL refused on this machine | Linked SQLite carries the WAL-reset bug (3.7.0–3.51.2; fixed 3.51.3+, backports 3.50.7/3.44.6) | `sqlite_support.py` keeps the database on DELETE and names the build in the warning; `hermes_cli/sqlite_runtime.py` probes report the version so installers can fix it |
| btree corruption on macOS (`btreeInitPage error 11`) | macOS `fsync()` doesn't guarantee durability; WAL checkpoint race with process termination (launchd shutdown) | `_enforce_macos_synchronous_full()` sets `synchronous=FULL`; `_apply_macos_checkpoint_barrier()` enables `checkpoint_fullfsync=1` (F_FULLFSYNC at checkpoint boundaries) |
| Reads slow under many profiles / high fd pressure | Read-connection ceilings reached, or the process is near EMFILE | Readers degrade to the shared writer connection (slower, not wedged); `persistence/sqlite/_state/readpool.py` bounds 8 per file / 24 per process with a 64-fd reserve |
| FTS5 module missing | Python built without FTS5 | Disables full-text search; message persistence still works |
| FTS5 checksum mismatch | Index and table disagreed on indexed content | Rebuilt on demand; the index reads from the stable `messages_fts_src` projection so rebuild and triggers can't disagree again |
| Malformed schema (duplicate messages_fts) | Crash during FTS5 creation | Auto-repair: de-duplicate `sqlite_master`, or drop FTS and rebuild from messages |
| Memory file drift | Patch tool / manual edit / concurrent session | Detected at mutation time; backup created; mutation refused with remediation instructions |
| External provider timeout | Network / backend overload | Prefetch bounded at 8 s; sync work goes to the background executor; turn completes for user |
| Provider hung on shutdown | Backend wedged past the drain deadline | `shutdown_all()` abandons the queue after 5 s and reports exactly what it dropped (`shutdown_drain_state`) |
| Configured provider missing | Provider left core (catalog migration pending) | `hermes update` and agent init install the catalog plugin and surface every outcome to the user (§5.6) |
| Memory provider tool name collision | Plugin registers `clarify` or `delegate_task` | Rejected at registration; core tools always win |
| Poisoned memory entry | Threat pattern in MEMORY.md | Entry blocked from system prompt snapshot; user sees `[BLOCKED: …]` placeholder and can remove it |

---

## 17. Code Map

| File | Responsibility |
|---|---|
| `tools/memory_tool.py` | `memory` tool entry point, config wiring, write-approval glue, staged-entry pinning; re-exports from the store |
| `tools/memory_tool_store.py` | `MemoryStore`: entry lifecycle, batch ops, file locking, threat scanning, drift detection, consolidation-failure cap |
| `persistence/__init__.py`, `persistence/core/`, `persistence/conversation/`, `persistence/authority/` | Backend-neutral store contracts: repository protocols, typed records, profile scope, capability declarations, errors, identities |
| `persistence_assembly.py` | Profile-scoped store construction (`open_persistence()`, read-only readers), health checks, store location |
| `persistence/sqlite/_schema_ddl.py`, `_schema.py` | `SCHEMA_SQL`, `SCHEMA_VERSION = 35`, migration chain, `_reconcile_columns()`, FTS5 setup incl. the `messages_fts_src` projection and deferred-rebuild protocol |
| `sqlite_support.py`, `persistence/sqlite/_holder.py` | WAL application/fallback, WAL-reset-bug refusal, WAL size limit, connection holders, macOS `synchronous=FULL` / `checkpoint_fullfsync` |
| `persistence/sqlite/_state/readpool.py` | Read-connection budgeting (per-file/process permits, fd-headroom gate) |
| `persistence/sqlite/_state/common.py`, `lockowners.py`, `lockguard.py` | PID-namespace-qualified lock/lease holder probing and write-lock holder diagnostics |
| `persistence/sqlite/conversation/_store/messages.py` | Message CRUD incl. `message_uid`, `api_content` sidecar, display identity/order, compaction-aware restore |
| `persistence/authority/coordination.py`, `persistence/sqlite/authority/coordination.py` | Compression locks/leases, turn leases, durable delegation coordination, PID-liveness checks |
| `persistence/sqlite/conversation/_store/sessions.py` | Session CRUD, `workspace_key()`, listing/deletion/prune guards |
| `persistence/sqlite/gateway/`, `persistence/sqlite/conversation/_store/`, `persistence/sqlite/_state/` | Gateway recovery/routing, rewind, per-model usage, titles, search, repair, health, and other backend modules |
| `tools/session_search_tool.py` | `session_search()` tool with five shapes (discover, scroll, read, search-in-session, browse), explicit/confined cross-profile reads |
| `agent/memory_manager.py` | `MemoryManager`, provider orchestration, background executor + bounded drain, stuck-call gating, egress scrubbing, recall indicator, context fencing, tool injection, skill-scaffolding strip |
| `agent/memory_provider.py` | `MemoryProvider` ABC defining lifecycle, profile, config, and pre-compress-checkpoint contracts; `ctx_bound` contextvars propagation; `is_trivial_prompt` recall gate |
| `plugins/memory/__init__.py` | Provider discovery (bundled → user → project → entry points), `load_memory_provider()`, synthetic package registration |
| `plugins/memory/<name>/` | Bundled providers: byterover, holographic, openviking, retaindb |
| `hermes_cli/memory_provider_migration.py` | Catalog migration for providers that left core; outcomes surfaced at startup and on `hermes update` |
| `agent/auxiliary_client.py` | `call_llm()`, provider resolution chains, recovery ladder, Codex/Anthropic/Bedrock adapters, Portal attribution, temperature/compaction overrides |
| `hermes_state.py`, `hermes_state_common.py`, `hermes_state_registry.py`, `hermes_state_loop_guard.py` | Deprecated compatibility surfaces only; no session-storage implementation |
| `agent/agent_init.py` | Wiring `MemoryStore`, `MemoryManager`, external provider init (incl. `recover_at_startup`), profile-scoped kwargs assembly |
| `run_agent.py` | `_sync_external_memory_for_turn()`, `shutdown_memory_provider()`, `commit_memory_session()`, trivial-prompt recall gate, interrupt gating |
| `approval/write_approval.py` | Inline / staged approval gate for memory and skill writes |
| `approval/threat_patterns.py` | Injection/exfil pattern scanner used by memory, skills, and context-file loaders |

---

## 18. Summary

Hermes’ memory system is deliberately layered:

- **Core memory** (`MemoryStore`) gives the agent fast, bounded, curated notes that ride in the system prompt — frozen for the entire session to protect the API prefix cache.
- **Session storage** (`persistence/` + `persistence_assembly`) gives durable, full-text-searchable conversation history with zero LLM overhead, powering the `session_search` tool, the dashboard sidebar, and all analytics.
- **Pluggable providers** (`MemoryManager` + `MemoryProvider` ABC) give users the option to sync conversation state to external backends (bundled: Byterover, Holographic, OpenViking, RetainDB; formerly-bundled Honcho/Mem0/Supermemory/Hindsight now install from the plugin catalog with an automatic migration), but only one at a time to keep the tool surface small and predictable.
- **Auxiliary client** (`agent/auxiliary_client.py`) gives memory-related side tasks a reliable, fallback-rich LLM client without duplicating provider logic in every subsystem.

All three layers are coordinated through a single manager, background workers isolate slow backends from the hot path, and multiple hard boundaries (threat scanning, context fencing, drift detection, WAL-fallback, schema self-repair, compression-locking) keep the system resilient against corruption, attack, environmental variance, and provider outage.
