# bsqlite.sql

SQLite adapter implementing Blood's built-in `sql.Db` over `pkg/bsqlite` (`namespace bsqlite.sql`). The package holds no FFI bindings of its own and keeps `sql` free of storage dependencies.

## Layers

- `Open(path, .{})` opens a file with WAL, NORMAL syncs and foreign keys enabled. Override individual options with trailing arguments such as `Open(path, readers: 4, synchronous: .Full)`.
- `Memory` creates a fresh in-memory writer with foreign keys enabled and default statement caching. It requires `std.sys.Clock` and works without `std.sys.Fs`.
- `MemoryWith(...)` also accepts `busy_ms`, `stmt_cache`, `hash_key` and initial `migrations` applied via `sql.migrate` before entering the scope.

| Open option | Default | Effect |
|---|---|---|
| `journal_mode` | `.Wal` | `.Wal` requests WAL. `.Delete` selects the rollback journal, leaves an existing DELETE file in that format and disables pooled readers. |
| `synchronous` | `.Normal` | Sets the writer's `PRAGMA synchronous` to `.Off`, `.Normal`, `.Full` or `.Extra`. Lower settings can reduce durability on power loss. |
| `readers` | `0` | Requests read-only WAL connections. Reads use the writer outside Linux/macOS, when WAL is unavailable or when the file cannot yet be opened for reading. |
| `busy_ms` | `5000` | Bounds waits for SQLite locks, opening connections and checking out pooled connections. |
| `stmt_cache` | `.Lru { cap: 64 }` | Sets the per-connection prepared statement cache. Use `.Off` to disable it. |
| `hash_key` | `.None` | Uses an all-zero key for query hash tables. Pass `.Some(key)` to use a caller-supplied `std.crypto.SipKey`. |
| `trusted` | `false` | Skips the full B-tree and freelist admission walk and enables secondary-index fast paths. Use only for local databases you trust. |
| `scratch` | `.None` | `.Some(dir)` supplies a spill directory and skips parent directory creation. An empty string selects the database parent. An embedded NUL fails with `sql.Error.Usage`. |

For untrusted input, generate a key with `std.crypto.SipKey.random()?` and pass `hash_key: .Some(key)` to `Open` or `MemoryWith`. The pool reuses the key for every reader and writer, including replacement connections. Replacement writers also reapply the original journal, sync, trust and scratch options.

Every layer provides both `sql.Db` and the SQLite-specific peer service `Sqlite` (`pragma_i64`, `pragma_str`, `pragma_exec`, `last_insert_rowid`, `changes`, `wal_checkpoint`, `wal_checkpoint_mode`), maintains a bounded per-connection LRU prepared-statement cache (configurable via `sql.StmtCache`, default `DEFAULT_STMT_CACHE_CAP = 64`, keyed by `(stmt_id, sql)`, bypassed on `stmt_id == 0` or `StmtCache.Off`; `Lru { cap: 0 }` fails with `sql.Error.Usage`), and drains/closes all cached statements and open connections on `provide` exit (rolling back any uncommitted active transaction best-effort).

## Usage

```blood
@derive(sql.Row)
pub struct Item {
    pub id: i64,
    pub name: str,
}

provide { std.sys.Clock.Live, bsqlite.sql.Memory } {
    sql.exec_script("CREATE TABLE items(id INTEGER PRIMARY KEY, name TEXT NOT NULL)")?
    let created = sql.returning_one<Item>(
        "INSERT INTO items(name) VALUES(?) RETURNING id, name",
        [sql.text("alpha")],
    )?
    let found = sql.query_one<Item>(
        "SELECT id, name FROM items WHERE id = ?",
        [sql.int(created.id)],
    )?
    assert found.name == "alpha"
}
```

## Transactions and Pooling

Share one `bsqlite.sql.Open`, `Memory`, or `MemoryWith` across scoped `fork` tasks within its `provide` scope instead of opening a separate database per task. Even though Blood's built-in `sql.Db` is not marked `shareable`, scoped `fork` checks the concrete layer's state and `Open`/`Memory`/`MemoryWith` store their shared state in `std.sync.Mutex`, `std.sync.Channel`, and `std.sync.Atomic`. `bsqlite.sql.Sqlite` is also `shareable`.

- The single writer serves queued callers in FIFO order. A transaction keeps its connection until it ends. A caller waiting longer than `busy_ms` leaves the queue with `sql.Error.Busy`.
- `Db.begin(.ReadOnly)` checks out a WAL reader when the pool has readers. Each transaction keeps its own snapshot and can overlap other readers and a writer. If all readers are checked out, it waits up to `busy_ms`. With zero readers it uses the writer. Writes in either case fail with `sql.Error.Transaction`, including writes issued through `Query` or a batch.
- Transaction IDs are monotonic and non-zero (`1..=u64.MAX`) and never reused; once exhausted, `Db.begin` fails with `sql.Error.Transaction`.
- Nested transactions inside an active `sql.tx` or `sql.tx_write` **must** use `provide { sql.InTx(tx.id()) }` (savepoints), not a second `Db.begin` or top-level `sql.exec`.
- `Sqlite.last_insert_rowid()` and `Sqlite.changes()` read from the active transaction's writer connection when called from the job that opened it, and acquire the writer connection otherwise (respecting `busy_ms`). On legacy 256-byte TLS hosts where `std.tasks.job_id()` returns `0`, in-transaction calls fall back to writer checkout and fail with `sql.Error.Busy`.
- `TxMode.Deferred` and `TxMode.ReadOnly` run `BEGIN DEFERRED`; `TxMode.Immediate` runs `BEGIN IMMEDIATE`; `TxMode.Exclusive` runs `BEGIN EXCLUSIVE`.
- `Db.begin_with_foreign_keys` probes `PRAGMA foreign_keys`, toggles it when it differs, and runs `BEGIN IMMEDIATE` under one writer lease, restoring the prior mode before releasing the writer on every exit path (replacing a file-backed writer configured to the prior mode, or poisoning the pool, on poison or restore failure).
- On `Open` with `readers > 0`, `TxScope.Auto` `BatchKind.Query` calls (and read-only batches) read from the reader pool when available; use `Exec`, `Returning`, or `sql.tx` (`TxScope.In`) for writes and read-your-writes inside a transaction.
- If `Db.commit` fails while the SQLite transaction remains open, the transaction stays registered so the caller's `Db.rollback` can clean it up. If a `TxScope.In` call ends the SQLite transaction (e.g. `INSERT OR ROLLBACK` or explicit `COMMIT`/`ROLLBACK`), the `tx_id` is retired immediately and the connection is returned so later calls fail with `sql.Error.Transaction` instead of autocommitting. When that happens mid-batch inside a single `run_batch`, trailing operations are skipped and the whole call fails with `sql.Error.Transaction` (discarding per-op outputs) even when earlier operations already committed.
- Poisoning is detected directly from `bsqlite.Database.is_poisoned()` (so non-poisoning faults such as `ResourceLimit` keep the connection and in-memory data intact). A poisoned file-backed connection (writer or reader) is closed and replaced with a fresh handle, retrying transient `Busy` up to a fresh `busy_ms` budget (`0` and Wasm make a single attempt without timed retries); if replacement fails (or on an in-memory database), the pool fails closed with `sql.Error.Transaction` (or drops the reader slot).
- Only writers configure `journal_mode`, `synchronous`, and `foreign_keys`; read-only WAL readers only apply `busy_ms` (clamped to `0..2^31-1` ms for SQLite, saturated in nanoseconds for pool checkout). `Open` shares one `busy_ms` wait budget across opening and configuring the writer and any initial WAL readers when contending with `Busy` (`0` and Wasm make a single attempt without timed retries), and leaves `busy_ms` applied on the returned connections. Cancellation is cooperative via `busy_ms` rather than preempting an in-flight statement.
- Non-transaction `run` (`TxScope.Auto`), `run_batch`, and `exec_script` calls that leave an uncommitted transaction open are rolled back before returning the connection and fail with `sql.Error.Transaction`.

## Conversions and Errors

- `BatchKind.Query` and `BatchKind.Returning` (both `Auto` and `In`) step `bsqlite.Statement` directly into `sql.Rows` without an intermediate `bsqlite.RowSet`, cancelling any pending draining `RETURNING` write boundary via `Statement.cancel` on failure (such as a mid-drain UTF-8 `Decode` error).
- `sql.Val.Bool` binds as `1` / `0` (`INTEGER`); SQLite `TEXT` is validated as UTF-8 on read (failing `sql.Error.Decode` on invalid UTF-8).
- Passing more than `32_766` bound parameters (matching `sql.Dialect.Sqlite.caps().max_bind_params`) fails with `sql.Error.Usage` in both uncached and cached statement execution.
- Unsupported SQL features, missing schema objects (`bsqlite.Error.NotFound`), invalid argument counts, and ambiguous references fail with `sql.Error.Usage`, matching Blood's built-in `sql` taxonomy.
- `Db.dialect()` returns `sql.Dialect.Sqlite`.
- **Clock:** `Open`, `Memory`, and `MemoryWith` require `std.sys.Clock` (auto-wired to `std.sys.Clock.Live` in eligible `main` entry points; provide `std.sys.Clock` explicitly in `test` blocks and non-`main` code, or declare `needs { std.sys.Clock }`) and stamp each connection's UTC wall clock from `std.sys.Clock.wall()` before each `run` statement, each operation in `run_batch`, `exec_script` (once on entry), `commit`, and writer pragma query. Provide `std.sys.Clock.Fixed` or `std.sys.Clock.Test` in tests for deterministic timestamps. `'localtime'` and `'utc'` modifiers remain at UTC offset 0 (matching `bsqlite`'s real-clock mode).
