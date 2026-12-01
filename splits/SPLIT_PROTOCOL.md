# 3-Way Locked Split Protocol (`DEV` / `VAL_DEV` / `VAULT_FINAL`) — `WEFT-Ribo`

> **Mandatory Rule (`docs/META_PLAN.md` §3.3):** All three splits MUST be defined, generated deterministically, and SHA256-hashed during **`CP0`** *before* inspecting any positive discovery data. **`VAULT_FINAL` MUST remain untouched until `CP3` is explicitly signed off.**

> **Post-Chimera Power Rule (2026-12-01):** Use single-axis paralog-clustered gene splits (`40% DEV / 30% VAL_DEV / 30% VAULT_FINAL`) with **continuous all-covered-codon scoring + 6-class (`25 df`)** as the Stage-1 primary engine. Report exact covered-codon $N_{\text{dev}}$ & `MDE_80%` in `CP0`.

## Planned Split Architecture (Populate Exact Counts & Hashes at `CP0`)
- **`DEV`:** 40% paralog-clustered (`>= 70%` AA identity grouped!) genes per organism + dev Mikl PRF scaffolds.
- **`VAL_DEV`:** 30% paralog-clustered genes for CP1–CP3 audit follow-ups & `choros`/`iXnos` tuning.
- **`VAULT_FINAL` (SEALED UNTIL CP3 CLEARS):** Untouched 30% paralog-clustered genes + untouched external disome/human cohorts.

## Split Registry & SHA256 Checksums
*(Populate at `CP0` before flipping `AUDIT_DEBT = RED` for `HANDOFF_CP0.md`.)*

| Split | Role | Exact File / Manifest Path | $N$ Units | Seed / Rule | SHA256 | Seal Status |
|---|---|---|---:|---|---|---|
| `DEV` | Day 1–2 smoke & rapid iteration | *(TBD at CP0)* | — | — | `TBD` | `OPEN (CP0)` |
| `VAL_DEV` | Internal replication & CP1–CP3 audit follow-ups | *(TBD at CP0)* | — | — | `TBD` | `OPEN (CP1+)` |
| `VAULT_FINAL` | Single-shot untouched final confirmation | *(TBD at CP0)* | — | — | `TBD` | **`SEALED (UNLOCK ONLY POST-CP3)`** |

## Unseal Log (`VAULT_FINAL`)
- **Authorized Unseal Date:** *(Not yet unsealed)*
- **CP3 Cleared Commit:** *(Pending)*
- **Single-Shot Command & Output Artifact:** *(Pending)*
