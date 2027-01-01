# blood-sqlite

[![CI](https://github.com/grierj/blood-sqlite/actions/workflows/ci.yml/badge.svg)](https://github.com/grierj/blood-sqlite/actions/workflows/ci.yml)

A standalone SQLite engine and typed SQL adapter for Blood. Use the stock Blood 0.0.30 toolchain. The workspace pins it in [workspace.blood](workspace.blood).

| Package | Git path | Use |
| --- | --- | --- |
| [bsqlite](pkg/bsqlite/README.md) | `pkg/bsqlite` | Read and write SQLite files, prepare statements, inspect query plans |
| [bsqlite.sql](pkg/sql/sqlite/README.md) | `pkg/sql/sqlite` | Use Blood's built-in `sql.Db` with pooled connections or an in-memory database |

Read the [file access and concurrency limits](pkg/bsqlite/README.md#file-access-and-limits) before sharing files with SQLite. The SQL dialect covers a subset of SQLite. Keep backups and test your workload before deploying.

## Installation

For the engine alone, add `bsqlite` below. To use the typed SQL adapter, add `bsqlite.sql` alongside Blood's built-in `sql` package (`source: .Blood`), and allow the listed capabilities. Keep every direct reference to `bsqlite` in your workspace on the same Git source; mixing a bundled `.Blood` `bsqlite` with this repository can cause a dependency conflict.

```blood
Package {
    name: "example"
    caps: [.Clock, .Fs, .Random, .Stdio]
    deps: [
        Dep { name: "bsqlite", source: .Git { url: "https://github.com/grierj/blood-sqlite.git", tag: "v1.2.0", path: "pkg/bsqlite" }, caps: [.Clock, .Fs, .Random, .Stdio] }
        Dep { name: "sql", source: .Blood, caps: [.Clock] }
        Dep { name: "bsqlite.sql", source: .Git { url: "https://github.com/grierj/blood-sqlite.git", tag: "v1.2.0", path: "pkg/sql/sqlite" }, caps: [.Clock, .Fs, .Random, .Stdio] }
    ]
}
```

Run `blood pkg lock` and commit `package.lock`. The lock records the exact commit and content hashes. Use `blood pkg update` when ready to advance the dependency set.

## Development

```sh
blood pkg fetch
blood test --timeout=300
blood check
blood lint
blood build bsqlitecli.main -o /tmp/bsqlite
/tmp/bsqlite :memory: "CREATE TABLE t(id INTEGER PRIMARY KEY); INSERT INTO t VALUES (1); SELECT * FROM t"
```

The suite uses the installed Blood standard library, Blood's built-in `sql` package, and `verify` for tests only. Some interoperability tests use the `sqlite3` command. Package names follow their Blood namespaces, including the nested `bsqlite.sql` package. Keep test helpers in test batches so downstream builds only require the runtime capabilities.

## Benchmarks

Release in-process comparison on Linux x86_64 (`taskset -c 0`, 200k-row `items` table, 100-row `lookup` table, 20k-doc FTS5 `docs` table, in-memory write/JSON1 fixtures, on-disk WAL `synchronous=NORMAL`, SQLite 3.54.1 checksum parity) against pure-Rust and pure-Go SQLite implementations:

| Opponent | Language / Engine | Blood Win Rate | Geomean Speedup |
| --- | --- | ---: | ---: |
| **Turso** (`turso` 0.9.0-pre.10, `mimalloc` + `simd` + thin LTO) | Pure Rust | **22 / 22** *(no SQLite FTS5)* | **5.08× faster** |
| **FrankenSQLite** (`fsqlite` 0.6.0, native + `io_uring` + thin LTO) | Pure Rust | **27 / 27** | **13.97× faster** |
| **`modernc.org/sqlite`** (v1.63.0, Go 1.27.5) | Pure Go (`ccgo`) | **29 / 29** | **5.95× faster** |
| **`ncruces/go-sqlite3`** (v0.32.0 direct API, Go 1.27.5) | Pure Go (`wasm2go`) | **27 / 27** | **9.91× faster** |

Selected median latencies (µs, lower is better):

| Workload | Blood | Turso (Rust) | FrankenSQLite (Rust) | `modernc` (Go) | `ncruces` (Go) | Blood vs Fastest |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `index_range_count` *(trusted)* | **13** | 121 | 373 | 145 | 291 | **9.31×** |
| `index_range_agg` *(trusted)* | **28** | 307 | 436 | 211 | 334 | **7.54×** |
| `index_eq_count` *(trusted)* | **12** | 129 | 56 | 197 | 289 | **4.67×** |
| `scan_filter_sum` | **5,032** | 13,928 | 46,280 | 10,449 | 25,491 | **2.08×** |
| `scan_sum_int` | **5,402** | 10,084 | 38,193 | 18,611 | 39,359 | **1.87×** |
| `scan_sum_real` | **8,059** | 44,741 | 55,241 | 38,071 | 73,029 | **4.72×** |
| `order_real_limit20` | **5,841** | 39,668 | 52,944 | 44,307 | 73,479 | **6.79×** |
| `group_by_100_real` | **12,037** | 437,482 | 64,269 | 616,215 | 1,008,151 | **5.34×** |
| `group_by_text_50` | **10,545** | 262,587 | 59,898 | 412,750 | 592,097 | **5.68×** |
| `join_200k_100` | **18,312** | 139,275 | 422,395 | 138,348 | 337,251 | **7.56×** |
| `pk_point_5000x` | **16,783** | 24,581 | 234,837 | 62,161 | 49,391 | **1.46×** |
| `fts5_bm25_lim20` | **1,388** | N/A | 56,954* | 18,705 | 34,242 | **13.48×** |
| `bulk_insert_20k_mem` | **7,970** | 72,356 | 124,015 | 61,698 | 82,433 | **7.74×** |
| `point_upd_plain_2000x` | **843** | 8,953 | 47,411 | 5,163 | 7,260 | **6.12×** |
| `json_extract_20k` | **2,056** | 7,608 | 10,897 | 20,424 | 36,424 | **3.70×** |
| `wal_autocommit_200x` | **2,765** | 3,871 | 41,412 | 3,963 | 4,603 | **1.40×** |
| `sql_cached_ins_2000x` (`bsqlite.sql` vs `database/sql`) | **1,393** | N/A | N/A | 4,411 | N/A | **3.17×** |

Covering secondary-index rows use `Database.open_rw_trusted`, matching the index-trust model used by SQLite, Turso, FrankenSQLite, and the Go drivers; default untrusted `Database.open` validates every matched index row against the table B-tree (`284 µs` / `271 µs` / `518 µs`). `*` FrankenSQLite produced mismatched BM25/rank checksums against SQLite 3.54.1 on FTS5. See the standalone interactive dashboard in [docs/benchmarks.html](docs/benchmarks.html).

## Origins

Based on [anomalyco/blood at eb15346d](https://github.com/anomalyco/blood/tree/eb15346d291b45817df527904f02d94c310f8772) and the [query and write changes at b7080a92](https://github.com/grierj/blood/commit/b7080a92261cf31cdb85c3d6f884640d100f9cc3), aligned with upstream Blood 0.0.30 (`std`, `sql`, `verify`, owned `std.os.Fd` handles, incremental same-generation WAL refreshes, shared-WAL checkpoint sync elision, deferred writer reopen recovery, expanded `integrity_check` and trusted-writer guards, and upstream fixes). The writable WAL index reader uses `SharedReadWriteMap.copy_out`, and `bsqlite.sql` implements Blood's built-in `sql` package directly. The C ABI, compatibility shim, and external oracle tools remain upstream.

Local regression tests cover [rowid tiebreakers](https://github.com/anomalyco/blood/issues/2659), [counts on WITHOUT ROWID tables](https://github.com/anomalyco/blood/issues/3729), and [system-table DDL](https://github.com/anomalyco/blood/issues/3305). The latter two changes build on the approaches described by their reporters.

[MIT license](LICENSE) © 2026 Grier Johnson.
