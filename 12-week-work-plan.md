# 12-Week Mentorship Work Plan — OpenSSF BEAR (Winter–Spring 2027)

**Official Term Window:** January 18, 2027 – April 9, 2027 (`12` weeks)  
**Mentors:** Ejiro Oghenekome, Sal Kimmich (`ossf/wg-bear`)  
**Expected Program Outcomes:** Reproducible pipeline, verified public dataset, concise research report, and final community presentation.  
**Mentor Checkpoints:** Weeks `2`, `5`, `8`, `10`, and `12`.

---

## Phase 1 (Weeks 1–2 · Jan 18 – Jan 29): Protocol Alignment, Schema Freeze & Retrospective Check Audit

- **Tasks:**
  - Confirm research protocol with mentors across WG-BEAR methodology threads (`#56`, `#65`, `#69`, `#71`/`#76`, `#73`, `#77`, `#86`): prespecify **Governance-Weak (`Scorecard < 5.0`)** as the **primary** weak-package definition (keeping `< 4.0`, `Control-Weak`, `Advisory-Exposed`, and composite as labeled sensitivity alternatives) and lock the seven-state Scorecard denominator contract (`PASS`, `FAIL`, `INCONCLUSIVE`, `CHECK_MISSING`, `PROJECT_NOT_FOUND`, `TRANSPORT_OR_API_ERROR`, `EXCLUDED`).
  - Run a **retrospective check-level audit** of `bear-risk-pilot`'s `data/api_cache.json`: extract the **`531`** preserved `scorecard.checks[]` arrays (across `531` distinct repositories), audit scan `date`/identity alignment, and classify the **`81`** unindexed entries explicitly (`1` `PROJECT_NOT_FOUND` + `80` `CHECK_MISSING`/`scorecard`-omitted) without claiming complete corpus coverage.
  - Design Parquet/JSON schemas and `reproducibility-manifest.json`; select the **Stage 1 validation cohort (`24–32` roots)** and **Stage 2 pool (`120–160` roots)**, benchmarking native lockfile extraction on 5 test repos per ecosystem for `deps.dev` retirement resilience (`Dec 14, 2026` cutoff).
  - Reconcile bounded per-query OSV pagination PR work (`3230f17` reference) as guided by maintainers.
- **Expected Deliverables:** `docs/research-protocol.md`, retrospective check-audit note on the `531`/`81` split, `schemas/` validation suite, `sampling/candidate_cohort.json`, and `sampling/exclusions.json`.
- **Verification Criteria:** Mentor sign-off (Checkpoint #1, Week 2); automated schema tests validate additive seven-state denominators (`PASS..EXCLUDED == N_total_sampled`); retrospective extractor reconciles `531 + 81 == 612`.
- **Risks & Mitigations:** *Scope creep toward registry-wide scraping* → lock `120–160` root cap in Week 2 protocol.
- **Exit Gate to Phase 2:** Approved protocol, primary definition, schemas, and candidate sampling frame.

---

## Phase 2 (Weeks 3–4 · Feb 1 – Feb 12): Hardened Collection Pipeline & Live OSV/GUAC Validation

- **Tasks:**
  - Implement Stages 1–9: commit-pinned metadata, Syft `v1.57.2+` generation (CycloneDX `1.7` archival + `1.5` GUAC inputs), `purl-spec` normalizer, native lockfile/manifest DAG extractor (`deps.dev` archive comparison secondary), direct `api.scorecard.dev` + `GetProject` casing recovery, bounded OSV `POST /v1/querybatch` continuation archiving verbatim `.req.json`/`.resp.json` payloads, `runtime_toolchain` isolation, and `GUAC v1.1.0` explicit-edge ingestor.
  - Implement token-bucket rate limiting, exponential backoff (`429`/`5xx` honoring `Retry-After`), SHA-256 content-addressed caching excluding transient errors (`#71`), and manifest hashing.
  - Execute **live API validation milestones**: run a **5-root live canary** intentionally including high-advisory packages to validate real `api.osv.dev` `next_page_token` pagination, verbatim Scorecard `checks[]` capture, and real PostgreSQL-backed `GUAC v1.1.0` GraphQL parity end-to-end.
- **Expected Deliverables:** Containerized/pinned collector + live OSV/Scorecard/GUAC validation report closing the offline-only gap on `3230f17`.
- **Verification Criteria:** All 5 canary roots verify live OSV pagination status (`ok`/`incomplete`/`unknown`), explicit 7-state Scorecard tracking, and GUAC count parity; offline replay from saved `.body` blobs reproduces tables byte-for-byte.
- **Risks & Mitigations:** *GUAC schema friction or API throttling* → decouple Parquet intermediates from GUAC ingestion and persist per-batch checkpoints.
- **Exit Gate to Phase 3:** Passing 5-root live API validation and deterministic offline replay.

---

## Phase 3 (Week 5 · Feb 15 – Feb 19): Stage 1 Pilot Cohort (`24–32` Roots) & Precision Audit

- **Tasks:**
  - Execute full live collection and `GUAC v1.1.0` ingestion across the `24–32` root Stage 1 cohort (`6–8` per ecosystem).
  - Manually audit a stratified sample of package-to-repository mappings (monorepos, transferred repos, unmapped packages), verify PURL component-type stratification (`library`+`application` vs. `file`), and inspect live OSV pagination logs (`0` lost pages).
  - Conduct **Mid-Point Pilot Audit Review** with mentors (Checkpoint #2, Week 5).
- **Expected Deliverables:** `bear-dataset-v0.1.0-pilot` + `docs/pilot-audit.md`.
- **Verification Criteria:** 100% CONSORT attrition accounting across all `24–32` roots; zero unhandled crashes or unreported partial/unknown states.
- **Risks & Mitigations:** *High unmapped-repository rate in one ecosystem* → refine registry metadata lookup or bound uncertainty via `[L, U]` before scaling.
- **Exit Gate to Phase 4:** Mentor approval of pilot audit and Stage 2 launch readiness.

---

## Phase 4 (Weeks 6–7 · Feb 22 – Mar 5): Scaled Collection (`120–160` Roots), Quality Gate & Dataset Freeze

- **Tasks:**
  - Pre-resolve target repository commits on Day 1, then execute sharded collection across all `120–160` roots within a pinned `48–72` hour window to minimize Scorecard/OSV temporal drift.
  - Execute a formal **Pre-Analysis Data-Quality Checkpoint**: validate referential integrity, additive seven-state Scorecard denominators, PURL component-type sums, raw OSV POST/page completeness, explicit vs. heuristic GUAC edge separation (`#56`), and exact `eligible + partial + unavailable + below_threshold == total_roots`.
  - Freeze immutable public dataset (`bear-dataset-v1.0.0`) with CONSORT attrition table, BigQuery baseline comparison, data dictionary, and `SHA256SUMS`.
- **Expected Deliverables:** Frozen `bear-dataset-v1.0.0`, `docs/dataset-card.md`, and schema-validated `reproducibility-manifest.json`.
- **Verification Criteria:** `100%` pass rate on pre-analysis data-quality gate and clean-clone replay tests; Checkpoint #3 mentor sign-off before analysis starts.
- **Risks & Mitigations:** *Slow transitive trees in Maven/npm* → pre-screen Stage 2 manifests in Week 5 and record unresolved roots explicitly in `sampling_exclusions.json`.
- **Exit Gate to Phase 5:** Frozen, quality-gated `bear-dataset-v1.0.0`.

---

## Phase 5 (Weeks 8–10 · Mar 8 – Mar 26): Cluster-Aware Statistical Analysis, Ablations & Code Freeze

- **Tasks:**
  - **RQ1:** Compute seven-state check counts (`PASS`, `FAIL`, `INCONCLUSIVE`, `CHECK_MISSING`, `PROJECT_NOT_FOUND`, `TRANSPORT_OR_API_ERROR`, `EXCLUDED`), paired **Valid-Evaluated Failure Rate** and **Evaluability Rate**, ordinary Wilson 95% CIs strictly on independent single-repo outcomes, and **repository-cluster bootstrap CIs** (`B = 10,000`, `seed = 20270118`) on package-version / nested rates (`#65`, `#77`).
  - **RQ2:** Run depth-stratified (`depth=1` vs. `depth>=2`) prevalence under the prespecified **Primary (`Governance-Weak < 5.0`)** rule and all **Sensitivity Alternatives** (`< 4.0`, `< 3.0`, `Control-Weak`, `Advisory-Exposed`, composite), using **root-cluster bootstrap CIs** and coverage-gated `[L, U]` intervals.
  - **RQ3:** Compute downstream incidence `x_i`, Lorenz curves, discrete Gini ($G$), HHI and normalized HHI ($\text{HHI}^*$, guarding $M \le 1$), top-`k` shares, and monorepo multiplicity under cluster bootstrap CIs on explicit GUAC `IsDependency` edges.
  - Freeze analysis code in Week 10 after mentor technical critique (Checkpoint #4) and independent peer reproduction check.
- **Expected Deliverables:** Reproducible `analysis/` scripts with unit tests on Wilson/bootstrap/Gini/HHI edge cases, publication charts/tables, and sensitivity appendix.
- **Verification Criteria:** Single offline command regenerates every table, chart, and CI deterministically from `bear-dataset-v1.0.0`.
- **Risks & Mitigations:** *Over-interpreting nested observations or small cluster counts* → report cluster counts `C` alongside every bootstrap CI and avoid asymptotic claims when `C < 20`.
- **Exit Gate to Phase 6:** Mentor approval of frozen analysis results and figures.

---

## Phase 6 (Weeks 11–12 · Mar 29 – Apr 9): Reproducibility Audit, Report & Final Presentation

- **Tasks:**
  - Draft and revise the concise technical research report covering RQ1–RQ3 findings, `deps.dev` transition architecture, explicit limitations, and non-punitive maintainer recommendations.
  - Execute a cold-start clean-clone / fresh-container reproduction audit regenerating dataset metrics, tables, and charts offline (preserving explicit Tier-1 vs. Tier-2 GUAC container boundaries).
  - Prepare and deliver the final OpenSSF WG-BEAR community presentation (`15–20` min + Q&A) by April 9, 2027.
- **Expected Deliverables:** Final research report (`Markdown` + `PDF`), reproducibility verification log, reproducible PR(s) ready for `ossf/wg-bear`, and final presentation deck.
- **Verification Criteria:** Clean-environment reproduction succeeds; mentors confirm all four official deliverables are complete (Checkpoint #5, Week 12).
