# BloodBankai Architecture

`bloodbankai` is a flat Blood package (`namespace bloodbankai`) composed over `bloodunison`, `blooddb` (Format-2 `.bdb`), and `blas` / `blas.cblas` (macOS Apple Accelerate AMX/NEON).

## Module Map

| Layer | Modules |
|---|---|
| **Domain & Canonical** | `types.blood`, `canonical.blood`, `graph.blood`, `task_lifecycle.blood`, `sync.blood` |
| **Storage & Search** | `blooddb_store.blood`, `blooddb_v2.blood`, `accel_vector.blood`, `memory.blood` |
| **Governance & Ephemerals** | `gates.blood`, `rules.blood`, `wisps.blood` |
| **Formulas & Molecules** | `formula.blood`, `formula_presets.blood`, `mol_ops.blood` |
| **Briefing & Human UX** | `prime.blood`, `duration.blood`, `human.blood`, `human_input.blood`, `help.blood` |
| **CLI & Protocol** | `main.blood`, `cli_dispatch.blood`, `v2_cli.blood`, `cli_v3.blood`, `mcp.blood` |

## Dependencies

Declared in `package.blood`:
- `bloodunison` (`../bloodunison`) — hashing, evidence/trust kernel, SAP, BM25, LLM, metrics, TOML config.
- `blooddb` (`../BloodDB`) — single-file `.bdb` Format-2 versioned storage, branches, snapshots, 3-way merge.
- `blas` / `blas.cblas` — hardware-accelerated vector scoring via Apple Accelerate.

## Design Notes

- **Prefix discipline:** Every module prefixes its helpers (`can_`, `gph_`, `bdb_`, `wisp_`, `mol_`, `mops_`, `form_`, `fpre_`, `hum_`, `hin_`, `hlp_`, `dur_`, `prime_`, `v2cli_`, `cv3_`, `bdisp_`, `bcli_`) so parallel workers never collide in the flat namespace.
- **Plain-text help before JSON fallback:** `hlp_dispatch` runs first inside `cv3_dispatch` so `--help` and `help <verb>` always print human prose, never a JSON envelope.
- **Transparent normalization:** `cv3_normalize_args` and `cv3_expand_id_arg` translate human priorities, kind shorthands, relative durations, and short ID prefixes before delegating to `bdisp_dispatch` / `bcli_run`.
