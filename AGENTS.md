# AGENTS.md — BloodBankai Rules

- **Package:** `namespace bloodbankai` (flat namespace across all `.blood` files in `/Users/moe/bloodbankai`).
- **Dependencies already wired in `package.blood`:**
  - `bloodunison` (`../bloodunison`): use `bloodunison.Hash`, `bloodunison.hash_bytes`, `bloodunison.hash_equal`, `bloodunison.hash_to_hex`, `bloodunison.Evidence`, `bloodunison.Kind`, `bloodunison.Signer`, `bloodunison.TrustPolicy`, `bloodunison.TrustedKey`, `bloodunison.keys_admit`, `bloodunison.trust_refusal_name`, `bloodunison.SapSchema`, `bloodunison.sap_parse`, `bloodunison.sap_decode_as`, `bloodunison.bm25_tokenize`, `bloodunison.bm25_rank`, `bloodunison.repl_eval_line`, `bloodunison.mcps_eval_source`, `bloodunison.llm_complete_env`, `bloodunison.met_*`.
  - `blooddb` (`../BloodDB`): use `blooddb.*` for single-file `.bdb` versioned persistence, revision history, snapshots, branches, 3-way merge, BM25/SIMD vector search, and directed graph edges — replacing Mnesia + AaronDB's query/vector/projection layers.
- **Canonical types live in `types.blood`:** `TaskKind`, `TaskStatus`, `RelationType`, `Relationship`, `Task`. Never redeclare them.
- **Flat-namespace discipline:** Prefix all module-specific helpers with your module prefix (e.g., `can_`, `bld_`, `serde_`, `gph_`, `mut_`, `bdb_`, `sync_`, `gate_`, `wisp_`, `mol_`, `rule_`, `mcp_`, `cli_`) so parallel workers never collide.
- **Blood v0.0.23 idioms:** `let x = ...` (NO `let mut`), `.clone()` when keeping borrowed values, `move` for owned params, `needs { std.sys.Fs }` / `provide { std.sys.MemFs }` for hermetic tests, `@derive(Eq)` on value structs/enums.
- **Verification:** Always verify with `blood check` + `blood test` in your isolated shadow directory. Never edit files outside your assigned target.
