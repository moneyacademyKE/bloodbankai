# bloodbankai

Content-addressed task-memory mesh for agents — ported from [`bankai`](https://github.com/moneyacademyKE/bankai) to native **Blood (`v0.0.23`)**, backed by [`BloodDB`](https://github.com/0xkernveil/BloodDB) (single-file `.bdb` Format-2 versioned database), [`bloodunison`](https://github.com/moneyacademyKE/bloodunison), and **Apple Accelerate AMX/NEON** (`blas` + `blas.cblas`).

## Highlights

- **Single native binary:** `2.3 MB` Mach-O `arm64` executable.
- **25 `.blood` modules / ~26,227 LOC / 752/752 workspace tests passing.**
- **BloodDB Format-2 storage:** revision history, O(1) snapshots, branches, per-document diffs, 3-way field merge, and BM25/SIMD vector search.
- **Apple Accelerate speedup:** `blas.cblas` delivers **15.2×** speedup at `N=1,000 × 256` (`19 µs`) and **7.5×** at `N=10,000` (`253 µs`).
- **Beads-inspired Formulas & Molecules:** declarative `.formula.toml` templates with `for_each` fan-out and barrier join, 4 built-in presets, plus `mol pour`, `mol wisp`, `mol bond` (cycle-gated), and `mol squash` (collapses into summary task + memory insight while preserving `.bdb` history).
- **Human-first CLI ergonomics:** plain-text `--help` / `help <verb>` (19 verb pages), `--human` / `--pretty` task cards, field-level history diffs, ASCII `tree`, DAG `pipeline` bar, `P0..P4` / `urgent..backlog` priorities, `--bug`/`--feature`/`--epic`/`--wisp`/`--gate` shorthands, human durations (`+2h`, `tomorrow`, `30m`, `7d`, ISO-8601), Git-style prefix ID resolution (`3446` → `bk-3446`), and Levenshtein did-you-mean hints.

## Build & Test

Requires Blood toolchain `v0.0.23` and a workspace containing `bloodbankai`, `bloodunison`, and `BloodDB`:

```blood
Workspace {
    members: ["bloodbankai", "bloodunison", "BloodDB"]
}
```

```sh
cd bloodbankai
blood pkg lock
blood check
blood test
blood build bloodbankai.main -o ~/.local/bin/bloodbankai
```

## Quick Start

```sh
bloodbankai --help
bloodbankai help merge
bloodbankai init
bloodbankai create "Fix parser race" --bug --priority P0 --label core
bloodbankai list --human
bloodbankai pipeline
bloodbankai show 3446
bloodbankai prime
bloodbankai formula presets
```

## Command Groups

| Group | Verbs |
|---|---|
| **Core Tasks** | `init`, `create`, `list`, `ready`, `blocked`, `count`, `show`, `inspect`, `update`, `dep`, `reclaim`, `cycles`, `duplicates`, `stale`, `epic`, `history`, `export`, `analytics`, `tree`, `pipeline` |
| **Branches & Snapshots** | `branch`, `snapshot`, `diff`, `merge`, `search-v2`, `put-v2`, `get-v2`, `verify-v2` |
| **Workflows & Molecules** | `formula` (`list`, `presets`, `install-presets`, `show`, `cook`), `mol` (`list`, `instantiate`, `pour`, `wisp`, `bond`, `squash`), `wisp` (`create`, `list`, `promote`, `burn`, `gc`) |
| **Memory & Search** | `memory` (`remember`, `list`), `search`, `prime`, `onboard`, `stealth-path` |
| **Governance & MCP** | `rule`, `gate`, `sync`, `compact`, `backup`, `mcp`, `llm` |

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the module map.

## Release

- **Version:** `v0.1.0`
- **Binary:** `bloodbankai-v0.1.0-darwin-arm64` (`2.3 MB` native Mach-O `arm64`)
- **Verification:** `752/752` workspace tests passing (`0` failed, `0` skipped, `0` refused).
