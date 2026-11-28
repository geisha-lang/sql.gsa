# sql.gsa

Database-agnostic, pure-Geisha SQL abstractions (`sql` v0.1.0) with zero external dependencies across `native`, `wasm32`, `wasm-gc`, `js`, and `ios`.

## Modules

- `sql.value` — `SqlVal`, `SqlBytes` (binary-safe `ImmArray Int`), `SqlErr`, `ToSql` / `FromSql`, `ToRow` (`Generic`-derivable via `data T : ToRow { ... }`), `(:=)` named parameters, `p` positional helper
- `sql.row` — `SqlRow`, `SqlRows`, `ValDecoder`, and `std.codec`-style `RowDecoder` pipeline combinators (`succeed(...) |> col("id", i64) |> colOpt("note", text)`)
- `sql.conn` — Single-parameter `concept SqlConn c`, `SqlDialect`, portable `:name` -> `?`/`$N` rewriter (`bindNamedSql`), `withTx` (auto-commit / auto-rollback), `queryAs`, `queryOne`, `queryOneOpt`, `insertRow`, `upsertRow`
- `sql.dsl` — Dialect-aware, 100% parameterized pipeline Query & DML builders (`fromTable`, `select`, `where_`, `groupBy`, `orderByDesc`, `limit`, `insertInto`, `onConflictDoUpdate`, `updateTable`, `deleteFrom`)
- `sql.migrate` — Versioned transactional schema `Migration` runner (`migrate`, `schemaVersion`)

## Verification

```sh
geisha check
geisha doc sql
geisha test
```
