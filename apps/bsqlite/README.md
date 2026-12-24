# bsqlite

Command-line SQL script runner for SQLite `.db` files (including `-wal`) or `:memory:`, backed by [`pkg/bsqlite`](../../pkg/bsqlite/).

## Build and run

```sh
blood build bsqlitecli.main -o target/bsqlite
./target/bsqlite path/to/app.db "SELECT 1;"
./target/bsqlite :memory: < query.sql
```

## Options

- `--header` — print column names as the first row
- `--plan` — print the query plan and chosen index name on stderr
- `--trusted` — trust secondary indexes on reads and skip full verification on the first write. By default the first write checks the entire database, including B-trees and the freelist. Only use this flag for local files whose integrity you can vouch for.
- `-h`, `--help` — show help (`--version` / `-V` for version, `--completions` for shell completions)

## Tests

```sh
blood check apps/bsqlite/
blood test apps/bsqlite/
```