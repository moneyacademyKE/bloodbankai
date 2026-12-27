# bloodbankai

**[Live Website (BloodHeroUI Wasm)](https://moneyacademyke.github.io/bloodbankai/)** · **[Release v0.1.0](https://github.com/moneyacademyKE/bloodbankai/releases/tag/v0.1.0)** · **[Architecture](docs/ARCHITECTURE.md)** · **[Changelog](CHANGELOG.md)**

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

## Gap Analysis vs. Main Competitors

Honest comparison against **`gastownhall/beads` (`bd`)**, **`bankai`** (the BEAM/Gleam ancestor), and **Linear / GitHub Issues**:

| Capability | `bloodbankai` (`v0.1.0`) | `gastownhall/beads` (`bd`) | `bankai` (BEAM/Gleam) | Linear / GitHub Issues |
|---|---|---|---|---|
| **Binary / Footprint** | `2.3 MB` single native `arm64` binary | Go binary + Dolt SQL server/store | Requires Erlang/OTP BEAM VM + Mnesia | Hosted SaaS / browser / REST+GraphQL |
| **Storage & Versioning** | Single-file `.bdb` Format-2 (revisions, O(1) snapshots, branches, 3-way merge) | Dolt versioned SQL + `.beads/issues.jsonl` export | Mnesia + JSONL | Remote DB (no local branch/snapshot/merge) |
| **Vector / Hybrid Search** | Built-in BM25 + Apple Accelerate AMX/NEON (`15.2×` speedup at `N=1,000 × 256`) | SQL / text filtering | AaronDB + BM25 | Hosted text search |
| **Dependency Graph & `ready`** | First-class DAG, cycle refusal, policy-ordered `ready`, ASCII `tree`, `pipeline` | First-class DAG, `bd ready --json` | First-class DAG, `ready` | Flat/linked issues (limited transitive DAG) |
| **Formulas & Molecules** | `.formula.toml` cook + `for_each` fan-out/barrier join, 4 presets, `pour`/`wisp`/`bond`/`squash` | Full mature Formulas/Molecules + `bd mol` | Basic wisps/templates | None |
| **Trust / Governance / Gates** | Built-in signed trust policy, rules, approval gates, MCP | `AGENTS.md` + `beads-mcp` | Built-in | Org RBAC / PR reviews |
| **Human-Friendly CLI** | Plain-text help (19 pages), `--human` cards, history diffs, `P0..P4`, `+2h`/`tomorrow`, prefix IDs | Mature human + JSON CLI | JSON-oriented CLI | Web UI first |
| **Multi-User Remote Sync** | Local-first + replica trust/sync verbs (no hosted relay) | Dolt remotes (`bd dolt push`/`pull`) + team adoption | Local + sync verbs | Best-in-class hosted collaboration |
| **Ecosystem Integrations** | MCP stdio + `prime`/`onboard` | Mature plugins (Claude Code, Codex, Cursor, Droid) | MCP stdio | Vast webhooks/CI/Slack/PR integrations |

**Trade-off summary:** Pick `bloodbankai` when you want a zero-server, single-file `.bdb` task-memory mesh with native speed, Apple Accelerate vector search, signed governance gates, and Git-like branching/3-way merge right on disk. Pick **Beads (`bd`)** for multi-machine Dolt remote sync and broader agent-editor plugin adoption; pick **Linear / GitHub Issues** for cross-functional human teams and hosted CI/PR automation.

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the module map.

## Release

- **Version:** `v0.1.0`
- **Binary:** `bloodbankai-v0.1.0-darwin-arm64` (`2.3 MB` native Mach-O `arm64`)
- **Verification:** `752/752` workspace tests passing (`0` failed, `0` skipped, `0` refused).
