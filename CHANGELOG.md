# Changelog

## v0.1.0 - 2026-12-27

Initial native Blood (`v0.0.23`) port of `bankai` with BloodDB Format-2 versioning, Apple Accelerate BLAS, Beads-inspired Formulas & Molecules, and human-friendly CLI UX.

### Added
- **Core Task Mesh (Waves 1–3):** `types`, `canonical`, `graph`, `sync`, `blooddb_store`, `memory`, `task_lifecycle`, `gates`, `wisps`, `rules`, `mcp`, `main`, `cli_dispatch`.
- **BloodDB v2 & Acceleration:** `blooddb_v2`, `v2_cli` (`branch`, `snapshot`, `diff`, `merge`, `search-v2`, `put-v2`, `get-v2`, `verify-v2`), `accel_vector` (`blas` + `blas.cblas` Apple Accelerate AMX).
- **Briefing & Human Time (Wave 4):** `prime` (`prime`, `onboard`, `stealth-path`), `duration` (`+2h`, `tomorrow`, `30m`, `7d`, ISO-8601, relative ages).
- **Formulas & Molecules (Wave 5):** `formula` (TOML `.formula.toml` cook + `for_each` fan-out & barrier join), `formula_presets` (`release-ceremony`, `class-of-defect-repair`, `parallel-port-wave`, `health-patrol`), `mol_ops` (`pour`, `wisp`, `bond`, `squash`).
- **Human-Readable CLI UX (Wave 6):** `human` (`--human`/`--pretty` task cards, history diffs, memories, ASCII `tree`, DAG `pipeline`), `human_input` (`P0..P4`/`urgent..backlog`, `--bug`/`--feature`/`--epic`/`--wisp`/`--gate`, Git-style prefix IDs, Levenshtein did-you-mean hints), `help` (plain-text `--help`, `help <verb>`, `<verb> --help` across 19 verb pages).
- **Unified CLI Glue:** `cli_v3` wired into `main.blood`.

### Verification
- `25` `.blood` files, `26,227` total lines (`wc -l *.blood`).
- `752/752` workspace tests passing (`0` failed, `0` skipped, `0` refused).
- Built `2.3 MB` native `arm64` binary (`bloodbankai` `v0.1.0`).
- Live smoke tests passed for `--help`, `help merge`, `formula presets`, `init`, `create --bug --priority P0`, `list --human`, `pipeline`, prefix `show`, and `prime`.
