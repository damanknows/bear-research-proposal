# Correction Changelog: OpenSSF BEAR Proposal Materials

**Closeout Date:** `2026-12-12`  
**Audit Record Preserved:** [`FINAL-QUANTITATIVE-AUDIT.md`](FINAL-QUANTITATIVE-AUDIT.md)  
**Pilot Repository Status:** [`damanknows/bear-risk-pilot`](https://github.com/damanknows/bear-risk-pilot) untouched (`main` @ `add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab`, clean working tree).

---

## Summary of Resolved Findings

- **Resolved:** `5 / 5` core methodological & factual corrections (+ GUAC `/pull/3361` URL fix and `2026-12-03` / `2026-12-04` primary dates on `deps.dev` retirement).
- **Unresolved / Deferred Items (External or Live-Run Scope):**
  1. Direct LFX project UUID URL (`https://mentorship.lfx.linuxfoundation.org/project/...`) to be confirmed when opening the portal form (portal home linked in [`sources.md`](sources.md)).
  2. Live end-to-end validation of bounded OSV pagination (`3230f17`) and live `GUAC v1.1.0` container re-ingestion (cannot run in a static Tier-1 clone because `guac/blobstore/` and `guac/postgres-data/` are `.gitignored`; scheduled for Phase 2 Weeks 3–4).
  3. Mentor approval in Week 1 (`Checkpoint #1`) on locking `Governance-Weak < 5.0` vs. `< 4.0` or composite sensitivity and final 4th ecosystem confirmation.

---

## Detailed Change Ledger

### Correction 1: Scorecard `checks[]` Archival Claims (`data/api_cache.json` vs. `data/raw/*.json`)
- **Audit Finding:** Initial drafts of `research-proposal.md` §2 and `evidence-map.md` §2 falsely claimed `0` Scorecard `checks[]` arrays were archived because `deps.dev /v3/projects` embeds only `overallScore`.
- **Supporting Evidence Verified (`2026-12-12`):** Direct audit of `bear-risk-pilot`'s Tier-2 `data/api_cache.json` (`612` `/v3/projects/` URLs) proved **`531 / 612` (`86.76%`)** preserve non-empty `scorecard.checks[]` arrays (`14` checks each) belonging to **`531` distinct `scorecard.repository.name` repositories** (all `612` case-folded URL keys unique, `0` collisions), while `81` lack checks (`1` HTTP `404` `null` + `80` `200 OK` without `scorecard`). Only derived `data/raw/*.json` dropped `checks[]` (`run_benchmark.py`/`recover_graphs.py` extracted `overallScore` only). Meanwhile `data/api_cache.json` truly preserves **`0`** OSV `POST` entries (`api.osv.dev`).
- **Documents & Sections Updated:**
  - `research-proposal.md` §2 (Empirical Baseline), §3 (RQ1 Collection), §4 (12-Week Scope)
  - `evidence-map.md` §1 (Row 1) & §2 (Cached Scorecard `checks[]` vs. Absent OSV POST Payloads row)
  - `methodology.md` §1.3 (Stage 1 Validation Cohort retrospective check audit)
  - `12-week-work-plan.md` Phase 1 (Week 1–2 retrospective audit of the `531` cached arrays and explicit handling of the `81` unindexed records)
- **Remaining Limitation:** Preserved `531` check arrays reside in `.gitignored` `data/api_cache.json` (Tier 2) and require timestamp, identity, and coverage verification before retrospective use—never implying full corpus check coverage (`81` unindexed + `165` unknown descendants).

### Correction 2: Statistical Equations, Units & Repository-Cluster Bootstrap
- **Audit Finding:** Initial drafts of `methodology.md` and `research-proposal.md` named Wilson 95% CIs, Lorenz curves, Gini coefficients, and HHI without exact equations, unit assumptions, edge-case guards, or cluster-bootstrap inference for correlated package-version/cross-root observations.
- **Original Incomplete State:** Omitted all mathematical expressions; applied Wilson CIs to both `unique_repository` and `package_version` denominators without noting intraclass correlation $\rho = 1$.
- **Correction Applied:**
  - `methodology.md` §3.2 defines Wilson score `Center`, `HalfWidth`, and $CI_{95\%}$ ($z = 1.96$), restricts Wilson strictly to independent single-repo outcomes, and specifies **repository/root-cluster bootstrap** ($B = 10{,}000$, fixed PRNG seed `20270118`, percentile 2.5%/97.5% CI, retaining all cluster members, disclosing $C < 20$ small-cluster & sampling-bias limits) as primary CI for nested/shared RQ1, RQ2, and RQ3 statistics.
  - `methodology.md` §3.4 & §3.5 add exact discrete Gini ($G$), Lorenz coordinates $(F_k, L_k)$, HHI, and normalized $\text{HHI}^*$ ($\text{HHI}^* = 1.0$ for $M = 1, T > 0$; `null`/undefined for $M = 0$ or $T = 0$), plus the 7-field per-metric reporting metadata contract (`Population`, `Observation Unit`, `Numerator`, `Denominator`, `Missing-Data Handling`, `CI Method`, `Inference Status`).
  - `research-proposal.md` §3 (`RQ1`, `RQ2`, `RQ3`) and `12-week-work-plan.md` (Phase 5) updated to match cleanly within the word-count target.
- **Remaining Limitation:** Statistical clustering across repository *owners/organizations* (`ossf/wg-bear#38`) remains a structural feature documented alongside single-repository Wilson CIs.

### Correction 3: Primary Weak-Package Definition & Threshold `< 5.0` Reconciliation
- **Audit Finding:** Initial drafts listed `Governance-Weak`, `Control-Weak`, and `Advisory-Exposed` as co-equal bullets and conflicted with `bear-risk-pilot` (`< 4.0` primary vs. pilot's `< 5.0`).
- **Correction Applied:**
  - Declared **`Governance-Weak (Scorecard aggregate < 5.0)`** as the single **Primary Operational Definition** across `methodology.md` §3.3, `research-proposal.md` §3 (RQ2), and `12-week-work-plan.md` Phase 1 & Phase 5—preserving direct continuity with `bear-risk-pilot` (`scripts/run_ablation.py`) and `ossf/wg-bear` PR `#40` (`low=5`).
  - Clearly labeled `< 4.0` / `< 3.0` cutoffs, `Control-Weak` (`Maintained == 0`, `Vulnerabilities == 0`, `Dangerous-Workflow == 0`), `Advisory-Exposed` (confirmed third-party OSV match, isolating `runtime_toolchain`), and composite (`Scorecard < 5.0 OR Advisory-Exposed`) as **Prespecified Sensitivity Alternatives**, documenting distinct bias for each without conflating repository and package levels.
- **Remaining Limitation:** Final primary vs. sensitivity sign-off remains a Week 1–2 mentor checkpoint item (`Checkpoint #1`).

### Correction 4: Seven-State Scorecard Taxonomy & Explicit Additive Denominators
- **Audit Finding:** Initial `methodology.md` §3.1 and `research-proposal.md` §3 merged Scorecard `-1` inconclusive results with HTTP transport failures into `inconclusive_or_error` and omitted exact denominator equations.
- **Supporting Evidence Verified (`2026-12-12`):** In `data/api_cache.json` (`531 * 14 = 7,434` check records), valid Scorecard checks carry integer scores `0..10` (`2,689` `0`s; `3,179` `1..10`) alongside `1,566` `-1` inconclusive entries inside `200 OK` payloads, whereas `80` `200 OK` records omitted `scorecard` and `1` returned `404`.
- **Correction Applied:**
  - `methodology.md` §3.1, `research-proposal.md` §3 (`RQ1`), and `12-week-work-plan.md` Phase 1 & Phase 5 separate seven mutually exclusive states: `PASS`, `FAIL` (strict `0`, sensitivity `< 5` / `< 10`), `INCONCLUSIVE` (`-1` in `200 OK`), `CHECK_MISSING`, `PROJECT_NOT_FOUND` (`404`/unmapped), `TRANSPORT_OR_API_ERROR` (`429`/`5xx`/timeout/invalid JSON), and `EXCLUDED`, summing cleanly to $N_{\text{total sampled}}$, with explicit **Failure Rate** ($N_{\text{fail}} / (N_{\text{pass}} + N_{\text{fail}})$) and **Evaluability Rate** ($N_{\text{valid evaluated}} / N_{\text{total eligible}}$).
- **Remaining Limitation:** OpenSSF Scorecard evaluates integer `0..10` sub-scores rather than binary `1`/`0`, requiring explicit pass/fail threshold documentation per sensitivity cut.

### Correction 5: `deps.dev` Dates, GUAC PR Path & Fork Distinctions
- **Audit Finding:** `FINAL-QUANTITATIVE-AUDIT.md` Items 8–10 flagged missing exact publication/open dates on `deps.dev` sources and `/issues/3361` instead of `/pull/3361` for `guacsec/guac#3361`.
- **Correction Applied:**
  - `sources.md` §4, `research-proposal.md` §4, and `methodology.md` §2.2 state exact verified primary dates: `google/deps.dev#427` (**opened December 3, 2026**) and `https://blog.deps.dev/graph-deprecation/` (**published December 4, 2026**), retaining `Dec 14, 2026` new-graph cutoff, `May 20, 2027` API sunset, `deps_dev_v1` BigQuery archival, and continued `GetRequirements`.
  - Updated `guacsec/guac` link to `https://github.com/guacsec/guac/pull/3361` (`OPEN` PR created `2026-12-08T06:28:09Z`).
  - Preserved clear distinction across `ossf/wg-bear` (official), `damanknows/wg-bear` (applicant fork), `damanknows/bear-risk-pilot` (applicant pilot), and `charantejguniganti/wg-bear` (contributor fork) across all repository documents.
