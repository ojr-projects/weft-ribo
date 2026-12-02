# WEFT-Ribo

> **STATUS (2026-12-02): `PARKED — FOLDED INTO weft-audit`.** See [`PARKED.md`](PARKED.md) for why this standalone track was parked and where its highest-value auditing benchmarks now live.

**Multi-Compartment Ribosome Pausing, Collisions, Antibiotic `dd` & `Riboformer` Auditing**

*Part of the broader [WEFT](https://github.com/ojr-projects/WEFT) (`v1.0.0`) research ecosystem. Initialized 2026-12-01 under the cross-model adversarial auditing Meta-Plan (`docs/META_PLAN.md`).*

---

## Overview
- **Portfolio Blueprint Score:** `8.3 / 10` (see [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md))
- **Stage-1 Engine (`CP0`–`CP1`):** Python mixed-radix prototype (6-class/20-AA + circular-shift nulls) + frozen `WEFT v1.0.0` for downstream `4^2` nt & PRF MPRA (ZERO Rust forks in Stage 1)
- **Stage-2 Engine (`CP2+`, gated on `CP1` survival):** Sovereign specialized Rust crate inside `weft-ribo`: mixed-radix upstream 3-bit 6-class / 5-bit 20-AA × downstream 2-bit nt PEXT, AA-vs-synonymous Pythagorean KL split, read-length-shift guillotine, circular-shift transcript nulls
- **Primary Public Datasets:** `GSE86536` (*E. coli* Cam/Lzd), `GSE61619` (Ery/Tel), `GSE64488` (`Δefp`), `GSE75897` (Weinberg yeast no-CHX), `GSE89704` (eIF5A), `GSE115162` (21-vs-28 nt), `GSE145723`/`GSE158572` (yeast disomes), `GSE141918` (human disomes), Mikl 2020 PRF MPRA
- **Compute Policy:** Stage 1: Local (`<= 12T / 1h` on processed Ribo-seq counts/small BAMs). Stage 2 raw SRA FASTQ downloads/alignments (`> 15 GB`) or `Riboformer` bulk GPU inference: **escalate to AWS spot box**.

## Governance & Live State
- **Live Audit & Debt Status:** [`AUDIT_STATE.md`](AUDIT_STATE.md)
- **Master Roadmap & Kill Gates:** [`ROADMAP.md`](ROADMAP.md)
- **3-Way Locked Splits (`DEV` / `VAL_DEV` / `VAULT_FINAL`):** [`splits/SPLIT_PROTOCOL.md`](splits/SPLIT_PROTOCOL.md)
- **Implementer & Auditor Charters:** [`AGENTS.md`](AGENTS.md) (Neon) · [`CLAUDE.md`](CLAUDE.md) (Fable)
- **Running Audit Log:** [`docs/audit/AUDIT_LOG.md`](docs/audit/AUDIT_LOG.md)

## Target End-State (If Surviving `CP1`–`CP4`)
1. Technical Report (`paper/weft_ribo_technical_report.pdf`)
2. Development & Process Report (`paper/weft_ribo_process_report.pdf`)
3. Interactive GitHub Pages Showcase Site (`explainer/index.html`, linked from the master WEFT Hub)

*(If falsified at `CP1`, closes cleanly with an honest 1-page `KILL_REPORT.md`.)*

## License
MIT (see [`LICENSE`](LICENSE)).
