# AGENTS.md — Maintenance & PR Rules (`sql.gsa`)

Pure-Geisha, zero-dependency database protocol & typed SQL layer (`SqlVal`, `RowDecoder`, `ToRow`, `SqlConn`, `sql.dsl`, `sql.migrate`).

## Invariants

- **Zero C/FFI dependencies**: Keep `geisha.toml` free of `[deps]` and `[target.native]` so `sql` builds cleanly across `native`, `wasm32`, `wasm-gc`, `js`, and `ios`.
- **Single-parameter `SqlConn`**: Keep `concept SqlConn c` single-parameter so static monomorphization resolves cleanly across all drivers.
- **100% Parameterized DSL**: `sql.dsl` must always emit `?`/`$N` placeholders + `List SqlVal` rather than interpolating string literals.
- **Verification**:
  ```sh
  MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
  MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc sql >/dev/null
  MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
  ```
