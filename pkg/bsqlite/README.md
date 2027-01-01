# bsqlite

Pure-Blood SQLite 3 reader, transaction engine and WAL writer. Reads real databases and uncheckpointed WAL frames, runs SQL scripts, edits B-trees page by page, and publishes via rollback journals or WAL transactions. No `unsafe`, no `.copy()`. Read [file access and limits](#file-access-and-limits) before sharing a file with SQLite.

## Quick start

CLI: `apps/bsqlite/` (`bsqlitecli.main`).

```sh
blood build bsqlitecli.main -o /tmp/bsqlite
/tmp/bsqlite [--header] [--plan] [--trusted] path/to/file.db ["SQL script"]
```

`--header` prints column names before each nonempty result; `--plan` prints the access path and selected index name on stderr. `--trusted` allows reads to use secondary indexes without checking the table and skips full verification before the first write. Use it only for local databases whose integrity you can vouch for. Stdin scripts and `:memory:` work. **A SQL error leaves stdout empty for the entire script**; an error discards the open transaction, earlier commits survive, and an open transaction at end of input rolls back.

## Library API

Dependency: `Dep { name: "bsqlite", caps: [.Clock, .Fs, .Random, .Stdio] }`. `Database` owns one validated snapshot and catalog with typed `?`/`?NNN` binding (1–32,766; values are bound, never interpolated):

```blood
let db: bsqlite.Database = bsqlite.Database.open("/path/to/app.db")?
defer bsqlite.Database.close(move db)
let params: Vec<bsqlite.OwnedVal> = [bsqlite.OwnedVal.Int(42)]
let rows: bsqlite.RowSet = db.query_params("SELECT id, name FROM items WHERE id = ?", params.view_of())?
```

**Set the clock before using SQL dates.** Until you do, it is stopped at 2026-12-15 16:00:00 UTC, so results repeat exactly. That affects `'now'`, `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP` and columns that default to them. The clock stays at the time you set, so set it before each statement that needs the current time:

```blood
db.set_clock_wall_ns(std.sys.Clock.wall().ns)
```

- `'localtime'` is UTC unless you call `db.set_zone_offset_s`.
- [`bsqlite.sql`](../sql/sqlite/README.md), `execute_script_stdio` and the command-line tool set the clock for you, in UTC. A script keeps the time it started.
- `execute_script` and `execute_script_in` always use the stopped clock.
- From C, `bsqlite_set_real_clock(db, 1)` turns on the current time, in UTC. `bsqlite_set_clock_ns` sets a fixed time and time-zone offset. Use that one in Wasm, where the clock otherwise stays stopped.

**Seed `random()` and `randomblob()` before calling them.** New `Database` handles start unseeded and fail SQL `random()` / `randomblob()` with `Error.UnseededRandom`. Call `db.seed_random()?` (requires `std.sys.Random`) or `db.set_random_seed(seed)?` (32-byte ChaCha20 key; deterministic for tests) to seed or reseed a connection. [`bsqlite.sql`](../sql/sqlite/README.md), `execute_script_stdio`, `execute_script_stdio_trusted`, and the CLI seed connections automatically from `std.sys.Random`; `execute_script` and `execute_script_in` start unseeded.

`Database.open` stays a reader. Writers use `open_rw(path)` or `open_writer(path, scratch)`; existing files must pass writer admission. `Database.export_bytes()` exports the committed database as a standalone SQLite `Vec<u8>` image in a single pass (`[]` when empty; WAL header bytes `18..19` normalized to `1, 1`; capped at 128 MiB; fails `Error.Transaction` inside a transaction and `Error.Busy` while a statement is active). `exec` discards output, returns the final `Outcome`, stops at first error, and does not roll back at end of input (close does). `write_tsv_params` writes bound queries. After a failed publish, close and reopen; never assume the commit is absent. Typed SQL: Blood's built-in `sql` package and [pkg/sql/sqlite](../sql/sqlite/README.md); script helpers: `execute_script`, `execute_script_in`, `execute_script_stdio`, `execute_script_stdio_trusted`.

`Outcome.plan_index` is the name of the secondary index used by the final access path, or `.None` for a table scan. The planner can use a partial index when the query includes every conjunct of its predicate. If an automatic probe reaches its rowid budget, the planner can try up to three other indexes before scanning the table.

`prepare` takes one statement (DML/DDL on a reader fails `Transaction`); when the owner is known, check both the step result and `bsqlite.Statement.finish_owned(move st, mut db)?`. This consumes the statement even on failure and traps on an ownership mismatch. Use `cancel_owned` to roll back a pending `RETURNING` write. To handle an ownership mismatch explicitly, use `bsqlite.Statement.finish(move st, mut db)` (consumes the linear statement even on `Failed(e)`; `WrongOwner(st)` returns it for the right database; if the parent closed first, consume orphans with `Statement.release_closed(move st)`). Many idle statements can coexist; while one yields rows, interleaved/re-entrant calls on the same database return `Busy`. A poisoned pager requires finishing all statements and closing without retry. For `RETURNING` writes, a yielded row is **not** a commit acknowledgment: `Done`, early `reset`, or `finish` completes the write once (and runs autocommit deferred FK checks) — always check its error.

`st.bind(index, value)` borrows the input and copies text or blob bytes. Use `st.bind_owned(index, move value)?` to transfer an `OwnedVal` buffer directly into the statement. Both forms keep bindings across `reset` until you rebind, call `clear_bindings`, or finish the statement.

Controls: `BEGIN/COMMIT/ROLLBACK`, `SAVEPOINT/RELEASE/ROLLBACK TO` (up to 64 savepoints). Default `open*` constructors currently retain an all-zero hash key; call `*_with_key(..., key: std.crypto.SipKey)` with a key from `std.sys.Random` when querying untrusted data (HashDoS protection). `open_rw_trusted` / `open_writer_trusted` skip full B-tree/freelist admission and trust secondary indexes: caller-vouched local files only. `PRAGMA integrity_check` checks live B-trees, `NOT NULL`/`STRICT` column rules, secondary indexes, the freelist, and full page ownership (skipping the total-page count check on `auto_vacuum` headers); use `Database.open_writer` when upfront verification on open and refresh is required.

When full writer admission finds only secondary index order or uniqueness errors, or an out-of-order `WITHOUT ROWID` primary tree, the connection accepts only `REINDEX` and rollback. Other statements fail with `Error.Corrupt`. Run `REINDEX` to rebuild all indexes and clustered primary trees. A table or collation name selects matching trees. A targeted repair leaves the connection restricted until every index passes verification and the repair commits. Structural damage still prevents opening a writer.

`Database.last_error_message()` returns the trigger's `RAISE` text as an `Option<str>` until the next statement. The CLI and `bsqlite_errmsg` report the same diagnostic. Schema edits other than `ADD COLUMN` are refused when a trigger belongs to the target table or references it in its guard or body.

Simple views, FROM subqueries and single-use CTEs can skip unused projections and evaluate an outer filter before projecting values. Explicitly materialized CTEs retain eager evaluation. Filters stay outside limits, offsets, joins, grouping, distinct results and window computations.

`PRAGMA max_page_count = N` limits growth on this connection. It returns the effective page limit, clamped between the current page count and 4,294,967,294. A nonpositive value reads the current limit. A write that exceeds it returns `Error.Full` and rolls back the transaction. The connection remains usable.

Schema inspection supports `SELECT name FROM pragma_table_info(?, 'main') WHERE pk > 0 ORDER BY pk`. The same syntax works for `pragma_table_xinfo`, `pragma_index_list`, `pragma_index_info`, `pragma_index_xinfo` and `pragma_foreign_key_list`. The schema argument is optional. Use `pragma_database_list()` with no arguments.

## File format and SQL support

Format follows SQLite 3: 100-byte header (page size 1→65536, format 1–2, `usable >= 480`, schema format 1–4, UTF-8), B-trees with overflow chains, and `sqlite_schema` parsing (`STRICT`, `WITHOUT ROWID`, `INTEGER PRIMARY KEY`, `COLLATE`, `DEFAULT`, generated columns, indexes, views). `-wal` verification streams with a bounded `page -> frame` map; hot rollback journals overlay read-only. Writes require UTF-8, schema format 4 or empty, `usable >= 480`, no auto-vacuum; reserved trailers are preserved; unsupported schema objects (expression indexes, non-FTS5 virtual tables) are refused on write.

**Supported:** SELECT/VALUES/non-recursive WITH, joins, set ops, subqueries (plus plain per-row correlated SELECT projection subqueries), `BINARY`/`NOCASE`/`RTRIM`, `GLOB`/`NOT GLOB`, grouping/ordering/limits, aggregates with `FILTER` (including `string_agg` without `ORDER BY`), 11 built-in window functions, SQLite scalar/JSON1/date-time functions, built-in unqualified `json_each`/`json_tree` table-valued functions (text/JSON5, including lateral joins; predicates on hidden `json`/`root` columns act as post-filters), `RETURNING`, conflict policies, upserts, foreign keys, `ALTER TABLE`, triggers, views, `VACUUM` / `VACUUM MAIN`. **Unsupported:** `WITH RECURSIVE`, `WITH` before `INSERT`/`UPDATE`/`DELETE`, `UPDATE ... FROM`, `RIGHT`/`FULL`/`NATURAL` joins, `REGEXP`, `MATCH` outside non-negated FTS5 queries (including `NOT MATCH` and schema expressions), custom collations, virtual tables (except FTS5 — default content-bearing, contentless `content=''` with `contentless_delete=0|1`, and external-content `content='...'` / `content_rowid='...'`, using `[porter] [unicode61 [remove_diacritics 0|1|2]]` with `columnsize=1` and `detail=full`; other options such as `prefix=` fail — and the built-in JSON and schema inspection functions), UTF-16, `VACUUM INTO` / `VACUUM <other>`, `ATTACH`/`DETACH`, `ANALYZE`, `EXPLAIN` (including `EXPLAIN QUERY PLAN`), `ORDER BY` inside aggregates, `json_group_array`, `json_group_object`, `json_pretty`, `jsonb_*`, super-journal, general correlated subqueries (beyond plain per-row SELECT projections); TEMP objects and trigger-body restrictions apply.

FTS5 columns marked `UNINDEXED` retain their content where available and contribute no tokens to searches or document lengths. `MATCH` supports phrases, trailing `*` prefixes, column filters such as `title:tea`, and parentheses. Implicit AND binds more tightly than explicit `AND`, which binds more tightly than `OR`. Use `ORDER BY rank` or `ORDER BY bm25(docs, 5.0, 1.0)` for the best matches first. Weights follow declaration order, including unindexed columns, and default to 1. The hidden `rank` column is NULL without MATCH. A bounded ascending rowid scan can stop after the requested matches and offset when all filters are pushed down.

**Durability:** `PRAGMA foreign_keys` defaults OFF per connection and must be toggled outside transactions (changing it inside one is a no-op); deferred checks run at `COMMIT`, transaction-opening `RELEASE`, or autocommit completion (including `RETURNING` reset/finish), and toggling `defer_foreign_keys` off mid-transaction can forget violations. WAL commits flush every commit by default on non-macOS platforms (and under explicit `FULL`/`EXTRA`). On macOS, an existing WAL (and a database switched to WAL, immediately when pageless or after its first page access when populated) defaults to `synchronous=1` (`NORMAL`), matching Apple SQLite. `synchronous=NORMAL` defers the WAL commit flush to checkpoint (**can lose recent commits on power failure**) and in `DELETE` mode omits the pre-arm journal sync and the post-unlink directory sync. `OFF` behaves like `NORMAL` in WAL mode (skips the per-commit drain; checkpoints still drain the log before backfilling, completing a non-passive checkpoint, or retiring a backfilled log) and performs no syncs in `DELETE` mode. `fullfsync` defaults `OFF` (`fdatasync` on Linux; `F_BARRIERFSYNC` or `fsync` on macOS); when `ON` and a per-commit WAL drain runs (i.e. non-macOS default, `FULL`, or `EXTRA`, not `NORMAL`, macOS default WAL `synchronous=1`, or `OFF`), it upgrades that drain to `fsync` on Linux or `F_FULLFSYNC` on macOS.

## File access and limits

A WAL commit can bring the current log to at most **262,144 frames** (`MAX_WAL_PAGES`). At 4 KiB per page, that is 1 GiB of page data plus frame and file headers. A commit that would exceed the limit returns `Error.WalFrameLimit`. A completed checkpoint frees frames for reuse once readers release the old log. Split larger transactions or use `PRAGMA journal_mode=DELETE`, which has no WAL frame cap.

On POSIX a read-only batch runs while SQLite commits and checkpoints in WAL mode: one snapshot per statement or one pinned snapshot for an explicit read transaction. Idle readers hold only shared presence locks, not a read mark; long transactions delay checkpoints and WAL reuse. Unrecognized rollback journals, unknown WAL versions, mismatched page sizes, or WAL headers disagreeing with a live `-shm` fail closed; contention returns `database is locked` — retry the batch. Without a live index, main plus `-wal` can be read without `-shm` (a zeroed/torn header means an empty log, as in SQLite recovery); an index appearing mid-scan discards the batch.

**Locking:** nonblocking `fcntl` open-file-description locks on Linux/macOS; a read-only `-shm` (cannot be opened writable) fails closed with `database is locked`, and a POSIX reader refuses the no-`-shm` WAL fallback when another main-file lock is visible. Rollback-mode writers hold one exclusive lease excluding all other users. POSIX WAL writers share the database, join the live `-shm`, and take the WAL write lock only per write transaction; `locking_mode=EXCLUSIVE` takes the lease at once (unlike SQLite's lazy acquire), `NORMAL` returns it. On Windows (`LockFileEx`), writers hold an exclusive main lock until close in both modes, even across `locking_mode=NORMAL`, and flush file handles with `FlushFileBuffers` (no directory sync). An idle `-shm` is pinned and invalidated by an exclusive Windows writer, while shared WAL mode, a reader seeing `-shm`, a live foreign `-shm`, a `-shm` not a whole 32 KiB multiple, or a 0-byte `-shm` (on write or checkpoint) are refused.

**Files/writes:** a lease holding its `-wal` can run statements through its descriptors after rename or unlink. On Linux and macOS, prepared DELETE-mode writes without `RETURNING` can continue editing private pages under the transaction's exclusive main lock after rename or unlink. A changed name makes commit fail before journal creation or publication. On Windows without a `-shm` file, the exclusive writer checks file identities on cache misses and before commit and checkpoint. New opens, mode switches and lease handback verify names against the descriptors. A mutable sidecar must report exactly one hard link when admitted: this includes `-shm` even for readers, and `-wal` and `-journal` for writers. The main file and read-only WAL/journal inputs may have hard links. Closing a writable connection when no other connection has the database open checkpoints committed frames into main and removes `-wal` and `-shm`; keep `-wal` with main while any connection is open or after an unclean exit. Use a private directory: admission does not prevent someone from adding links later, and new files use the default mode and umask. Writes edit pages in place, keep changes private until commit, spill to scratch when full, journal overwritten pages before DELETE commits, and append page 1 last for WAL commits. Malformed input fails closed with a typed `Error`.

## Related packages

See [bsqlite.sql](../sql/sqlite/README.md) for the typed SQL adapter and [the project overview](../../README.md) for installation. The Blood-side C/Wasm FFI entry points remain in `pkg/bsqlite/ffi/`, while the native C compatibility shim (`compat/`) and external oracle scripts live in [upstream Blood](https://github.com/anomalyco/blood/tree/eb15346d291b45817df527904f02d94c310f8772/pkg/bsqlite).
