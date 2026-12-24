# blood-sqlite

A standalone SQLite engine and typed SQL adapter for Blood. Use the stock Blood 0.0.22 toolchain. The workspace pins it in [workspace.blood](workspace.blood).

| Package | Git path | Use |
| --- | --- | --- |
| [bsqlite](pkg/bsqlite/README.md) | `pkg/bsqlite` | Read and write SQLite files, prepare statements, inspect query plans |
| [sql](pkg/sql/README.md) | `pkg/sql` | Bind values, derive row decoders, run migrations and transactions |
| [sql.sqlite](pkg/sql/sqlite/README.md) | `pkg/sql/sqlite` | Use `sql.Db` with pooled connections or an in-memory database |

Read the [file access and concurrency limits](pkg/bsqlite/README.md#file-access-and-limits) before sharing files with SQLite. The SQL dialect covers a subset of SQLite. Keep backups and test your workload before deploying.

## Installation

For the engine alone, add the first dependency below. To use all three packages, put these entries in the consumer's `package.blood` and allow the listed capabilities. Keep every direct reference to these names in your workspace on the same Git source. Mixing a bundled `.Blood` package with the fork can cause a dependency conflict.

```blood
Package {
    name: "example"
    caps: [.Clock, .Fs, .Stdio]
    deps: [
        Dep { name: "bsqlite", source: .Git { url: "https://github.com/grierj/blood-sqlite.git", branch: "master", path: "pkg/bsqlite" }, caps: [.Clock, .Fs, .Stdio] }
        Dep { name: "sql", source: .Git { url: "https://github.com/grierj/blood-sqlite.git", branch: "master", path: "pkg/sql" }, caps: [.Clock] }
        Dep { name: "sql.sqlite", source: .Git { url: "https://github.com/grierj/blood-sqlite.git", branch: "master", path: "pkg/sql/sqlite" }, caps: [.Clock, .Fs, .Stdio] }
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

The suite uses the installed Blood standard library and fetches `verify` for tests only. Some interoperability tests use the `sqlite3` command. Package names follow their Blood namespaces, including the nested `sql.sqlite` package. Keep test helpers in test batches so downstream builds only require the runtime capabilities.

## Origins

Based on [anomalyco/blood at eb15346d](https://github.com/anomalyco/blood/tree/eb15346d291b45817df527904f02d94c310f8772) and the [query and write changes at b7080a92](https://github.com/grierj/blood/commit/b7080a92261cf31cdb85c3d6f884640d100f9cc3). The writable WAL index reader uses ordered acquire loads available in Blood 0.0.22. The C ABI, compatibility shim, and external oracle tools remain upstream.

Local regression tests cover [rowid tiebreakers](https://github.com/anomalyco/blood/issues/2659), [counts on WITHOUT ROWID tables](https://github.com/anomalyco/blood/issues/3729), and [system-table DDL](https://github.com/anomalyco/blood/issues/3305). The latter two changes build on the approaches described by their reporters.

[MIT license](LICENSE) © 2026 Anomaly.
