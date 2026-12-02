# Master Roadmap & Kill-Gate Registry — `WEFT-Ribo`

> **STATUS (2026-12-02): `PARKED — FOLDED INTO weft-audit`.** See [`PARKED.md`](PARKED.md) for why this standalone track was parked and where its highest-value auditing benchmarks now live.

> **State at 2026-12-01 (Read This First After Restart or Compaction):**
> - **Phase:** Initial repository scaffold complete (`CP0` not yet started).
> - **AUDIT_DEBT:** `GREEN` (see `AUDIT_STATE.md`).
> - **Frozen Foundation Binary:** `/home/oliver/code/WEFT/rust/target/release/weft` (`v1.0.0`, read-only).
> - **Shared Reference Cache:** `/home/oliver/data/weft_shared/` & `/home/oliver/code/WEFT/data/` (check before downloading anything!).
> - **Standing Rule:** Zero CRISPR real-data analyses. Local ceiling `<= 12T / 1h` (escalate larger jobs to AWS EC2 spot).

---

### Post-Chimera `CP0` / `CP1` Restructure (2026-12-01)
- **Avoid the `361-df` Power Wall on *E. coli* `DEV`:** Splitting *E. coli* genes (`40% DEV`) leaves only `~2k–8k` binarized pause peaks, where an omnibus `20×20` (`361 df`) table collapses in power. Make **continuous weighted occupancy across ALL covered codons (`N = 100k–1M`) + 6-class physicochemical alphabet (`25 df`)** the **PRIMARY Stage-1 engine**; reserve `20×20` strictly for `P-site × A-site` or high-$N$ eukaryotic datasets that clear `CP0` `MDE_80%`.
- **Anti-Saturation Hairpin Gate (Mikl PRF & Disomes):** Require **on-anti-diagonal vs. distance-matched off-anti-diagonal `WC+GU` enrichment** + `GU > AC` strandedness + 1-line distinct-3-mer/dinucleotide baseline on downstream `+4..+36 nt` hairpins.
- **`CP0` Live Download & Post-Filter `N` Check:** Verify direct download URLs & footprint/wig availability for `GSE86536`, `GSE75897`, `GSE145723`, and Mikl 2020 PRF MPRA before closing `CP0`, and never rescue a null drug/KO `dd` with single-sample vs-background hits.

---

## Stage 1 — Zero-Rust Fast-Kill Funnel (`CP0` → `CP1`)

### Checkpoint `CP0` — Design, 3-Way Locked Splits & Real-Genome Null-Oracle Lock
- [ ] Populate & SHA256-hash `splits/SPLIT_PROTOCOL.md` (`DEV` / `VAL_DEV` / `VAULT_FINAL`) **before inspecting any positive discovery data**.
- [ ] Verify shared local references (`/home/oliver/data/weft_shared/`) and stage minimal Stage-1 datasets (`<= 15 GB` local scratch; escalate larger downloads to AWS).
- [ ] Build & run the **real-genome exchangeable null panel + oracle-fail tests**:
  - Real-transcriptome within-transcript × A-site-codon circular-shift/block nulls (`FWER <= 0.05`, `λ ∈ [0.95, 1.05]`), oracle-fail unstratified global codon perm (MUST explode), and **Read-Length-Shift Guillotine** (`28-nt` vs `30-nt` `GSE75897`: read-end biases MUST shift by `Δ = +2 nt`!).
- [ ] Benchmark trivial baseline + comparator positive control (`docs/DEV_INSIGHTS.md` §3.5).
- [ ] **HALT (`AUDIT_DEBT = RED`):** Commit named `CP0` snapshot, write `docs/audit/HANDOFF_CP0.md`, and wait for Claude Fable audit + O.J.R. triage before touching real positive data.

### Checkpoint `CP1` — 48-Hour Real-Data Kill-Gate Smoke Panel (`DEV` Split Only)
- [ ] Execute Stage-1 smoke tests using **Python mixed-radix prototype (6-class/20-AA + circular-shift nulls) + frozen `WEFT v1.0.0` for downstream `4^2` nt & PRF MPRA (ZERO Rust forks in Stage 1)**:
1. `GSE86536` Cam vs Untreated read-length-matched `dd`: recover `-1 Ala/Ser/Thr × P/A` at FWER `< 1e-3` with zero read-end-locked leakage.
2. Synonymous-vs-AA split: yeast `CGA-CGA` lands in Synonymous track; `Pro-Pro` (`GSE89704`) lands in AA track.
3. Mikl 2020 PRF MPRA: recover downstream WC stem anti-diagonal at FWER `< 1e-3`.
4. `choros` + `iXnos` held-out residual check on yeast.
- [ ] Evaluate every pre-registered Hard Kill Criterion in `docs/BLUEPRINT.md` honestly (zero moving goalposts!).
- [ ] **HALT (`AUDIT_DEBT = RED`):** Commit named `CP1` snapshot, write `docs/audit/HANDOFF_CP1.md`, and obtain Go / Pivot / Kill sign-off from O.J.R. + Claude Fable.
  - *If KILLED:* Write 1-page `KILL_REPORT.md` and archive cleanly.
  - *If GO:* Unlock Stage 2 below.

---

## Stage 2 — Specialized Engine & Full Discovery (`CP2` → `CP3`, Survivors Only)

### Checkpoint `CP2` — Core Engine Build & Sibling-Mode Parity
- [ ] Implement/pin Stage-2 engine: **Sovereign specialized Rust crate inside `weft-ribo`: mixed-radix upstream 3-bit 6-class / 5-bit 20-AA × downstream 2-bit nt PEXT, AA-vs-synonymous Pythagorean KL split, read-length-shift guillotine, circular-shift transcript nulls**.
- [ ] Verify `< 1e-8` numerical parity against Python reference, sibling-mode consistency across all test modes, and E6 multi-screen real-genome BH calibration.
- [ ] **HALT (`AUDIT_DEBT = RED`):** Write `docs/audit/HANDOFF_CP2.md` before launching full discovery sweeps.

### Checkpoint `CP3` — Full `DEV` + `VAL_DEV` Discovery, Comparators & Power Certificates
- [ ] Run full discovery & comparator benchmarks on `DEV` + `VAL_DEV` (escalating `> 12T × 1h` / `> 10 GB` VRAM / `> 15 GB` data jobs to AWS spot).
- [ ] Generate Fisher power / `MDE_80%` certificates and confounder ablations; verify zero hard-coded branches and purge all stale claims from `ROADMAP.md`.
- [ ] **HALT (`AUDIT_DEBT = RED`):** Write `docs/audit/HANDOFF_CP3.md`. **DO NOT unseal `VAULT_FINAL` until `CP3` clears!**

---

## Stage 3 — `VAULT_FINAL` Confirmation & Release Trio (`CP4` → Master Hub)

### Checkpoint `CP4` — Single-Shot `VAULT_FINAL` Confirmation + Sense & Equation Audit
- [ ] Freeze binary/parameters, tag pre-release, and run **once** on untouched `VAULT_FINAL`.
- [ ] Draft the **3-Artifact Release Trio**:
  - [ ] Technical Report (`paper/weft_ribo_technical_report.pdf` + `manuscript.tex` / `manuscript.md` / `tables.md`)
  - [ ] Development & Process Report (`paper/weft_ribo_process_report.pdf` + `process_report.tex`)
  - [ ] Interactive GitHub Pages Showcase Site (`explainer/index.html` + `.github/workflows/pages.yml`, verifying every Methods equation against code)
- [ ] **HALT (`AUDIT_DEBT = RED`):** Final Sense Audit, figure-to-artifact numerical check, and equation-to-code audit via `docs/audit/HANDOFF_CP4.md`.
- [ ] Tag `v1.0.0`, deploy GitHub Pages, and register link in the master `WEFT` Hub!

---

## Changelog
- **2026-12-01:** Initialized repository from `WEFT/adventures/META_PLAN.md` & `docs/BLUEPRINT.md` (`CP0` ready).
- **2026-12-01 (Post-Chimera Update):** Added 6 universal `META_PLAN.md` §3.7 safeguards (`CP0` `N`/`MDE_80%`, mappability/repeat/3-mer baselines, anti-saturation geometric gate, live download check, first-line vault guard) + track-specific `CP0`/`CP1` restructures.
