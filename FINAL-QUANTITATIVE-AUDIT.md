# Final Quantitative & Methodological Audit: BEAR Proposal Materials

**Target Package:** OpenSSF BEAR Winter–Spring 2027 Proposal Materials (staged in `damanknows/bear-research-proposal`)  
**Evidence Repository Checked:** [`damanknows/bear-risk-pilot`](https://github.com/damanknows/bear-risk-pilot) (`main` @ `add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab`)  
**Audit Date:** `2026-12-12`

> **Overall Finding:** Most baseline counts, PURL-less breakdowns, GUAC edge/advisory splits, GitHub attributions, and `deps.dev` retirement dates match primary evidence **exactly**. However, our independent recalculation of raw files uncovered **one important factual error** in the prior-limitation claim (`data/api_cache.json` **does** contain `531` Scorecard `checks[]` arrays, even though `data/raw/*.json` dropped them) and **four methodological/mathematical specifications** in `methodology.md` and `research-proposal.md` that required concrete formulas, clustering-aware bootstrap CIs, explicit weak-package primary/sensitivity labeling, and separation of `-1` inconclusive checks from HTTP transport errors.

---

## Summary Ledger (10 Audit Areas)

| # | Audit Area | Original Verdict | Key Finding |
|---|---|---|---|
| **1** | Baseline empirical counts (`16` repos, `1,015` descendants, `7,021` components) + missing `checks[]` / OSV POST claims | **NEEDS CORRECTION** | All `16`-repo, `1,015`-descendant, `850`-scored/`165`-unknown, and `7,021`-component figures are **VERIFIED**. However, the original claim that `deps.dev /v3/projects` embeds only `overallScore` without `checks[]` was **false against `data/api_cache.json`**, which preserves **`531`** full `scorecard.checks[]` arrays (only `data/raw/*.json` dropped them). OSV POST body absence is **VERIFIED** (`0` `api.osv.dev` entries in `data/api_cache.json`). |
| **2** | PURL-less SBOM breakdown (`908` `file`, `2` ML-model, `135 / 6,111` `library`+`application` = `2.21%`) | **VERIFIED** | Exact match across all `16` `data/sboms/*.cdx.json` files (`syft@1.57.2`, CycloneDX `1.7`). |
| **3** | GUAC explicit vs. heuristic edges (`1,045` vs. `1,091`) & `126/761` Go `CertifyVuln` + commands/versions | **VERIFIED** *(with Tier-2 replay note)* | Exact numbers verified in `guac/outputs/01..04.json` alongside compose images (`guac:v1.1.0`, `postgres:16`, `nats:2.9.17-alpine`) and `guac/run_queries.fish`. Note `guac/blobstore/` & `guac/postgres-data/` are `.gitignored`, so container re-ingestion is **NOT REPRODUCIBLE** from a clean Tier-1 clone without re-generating `1.5` SBOMs. |
| **4** | Mathematical formulas (`Wilson CI`, `Lorenz`, `Gini`, `HHI`), statistical unit & independence assumptions | **NEEDS CORRECTION** | Metrics were originally named in `research-proposal.md` and `methodology.md` without exact equations, estimators, $M \le 1$ guards on normalized HHI, or unit-specific independence assumptions. |
| **5** | Repository-level / graph-level clustering requiring bootstrap CIs | **NEEDS CORRECTION** | Applying ordinary i.i.d. Wilson CIs to `package_version` denominators or shared-dependency RQ2 rates violates independence ($\rho = 1$ within repository clusters); cluster bootstrap CIs are required. |
| **6** | Weak-package primary definition vs. labeled sensitivity alternatives | **NEEDS CORRECTION** | `< 4.0 (primary) / < 5.0 (sensitivity)` appeared inside Rule 1 of `methodology.md`, leaving Rules 1 vs. 2 vs. 3 (`Governance-Weak`, `Control-Weak`, `Advisory-Exposed`) co-equal without declaring one primary study rule or reconciling `< 4.0` vs. `bear-risk-pilot` `< 5.0`. |
| **7** | Separate representations & denominators for unavailable, inconclusive, failed, and missing data | **NEEDS CORRECTION** | Original `methodology.md` merged Scorecard `-1` (`inconclusive`) and HTTP transport errors into `inconclusive_or_error` and omitted explicit denominator equations summing all states to $N_{\text{total}}$. |
| **8** | GitHub links, commit SHAs, attribution & upstream PR status | **VERIFIED** *(1 minor URL label + local `/tmp` note)* | Every cited SHA (`add2cd1`, `0d191a7`, `8ecfbe9`, `3230f17`, `939293b`, `2f02151`, `16357c2`), comment permalink, and `OPEN` status verified via GitHub API on `2026-12-12`. Originally `guacsec/guac#3361` linked `/issues/3361` instead of `/pull/3361`, and `89/89` tests on `3230f17` require re-cloning `damanknows/wg-bear` (`fix/osv-querybatch-pagination`) since temporary `/tmp` worktrees cleared on restart. |
| **9** | Distinction between official `ossf/wg-bear` and contributor forks | **VERIFIED** | `ossf/wg-bear` is cleanly distinguished from `damanknows/wg-bear`, `damanknows/bear-risk-pilot`, and `charantejguniganti/wg-bear#3` across all deliverables. |
| **10** | `deps.dev` retirement & alternatives backed by dated primary sources | **VERIFIED** *(exact publication dates added in `sources.md`)* | Confirmed against `blog.deps.dev/graph-deprecation/` (**published Dec 4, 2026**) and `google/deps.dev#427` (**opened Dec 3, 2026**): new graphs stop **Dec 14, 2026**, API sunsets **May 20, 2027**, BigQuery `deps_dev_v1` retains history, and `GetRequirements` continues. |

---

## Detailed Verification Findings

### 1. Baseline Empirical Counts & Prior-Corpus Archive Audit
- **Verdict:** **NEEDS CORRECTION** (counts **VERIFIED**; original Scorecard `checks[]` claim **NEEDS CORRECTION**; OSV POST absence **VERIFIED**).
- **Exact Files & Evidence:** [`research-proposal.md`](research-proposal.md), [`evidence-map.md`](evidence-map.md), [`bear-risk-pilot/data/raw/`](https://github.com/damanknows/bear-risk-pilot/tree/add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab/data/raw), and Tier-2 `.gitignored` `data/api_cache.json`.
- **Independent Recalculation (`python3` over `16` `data/raw/*.json` files & `data/api_cache.json`):**
  - `16` repositories (`go: 4`, `pypi: 4`, `npm: 4`, `maven: 4`); `deps_dev.status`: `9` `ok`, `4` `ok_gomod_fallback`, `3` `ok_fallback_version` (`7/16 = 43.75%` required fallback).
  - `1,015` descendants (`depth > 0`): `850` scored, `165` unknown (`53` unmapped + `112` mapped without Scorecard); `4` OSV-positive, `1,011` OSV-empty.
  - Highlighted roots exact: `ossf/scorecard` (`9.7`, `228` desc, `82 < 5.0`, `45` unk = `19.7%`), `sigstore/cosign` (`8.1`, `291` desc, `92 < 5.0`, `34` unk = `11.7%`), `anchore/syft` (`8.0`, `338` desc, `139 < 5.0`, `50` unk = `14.8%`), `axios/axios` (`7.7`, `25` desc, `13 < 5.0`, `9` unk = `36.0%`), `colinhacks/zod` (`5.1`, `0` graph desc, `1,299` Syft components).
  - **`data/api_cache.json` (`1,533` GET URLs):**
    - `0` `api.osv.dev` POST entries exist (the only keys containing `"osv"` are `api.deps.dev` Go lookups for `osv-scalibr`, `osv-scanner`, `osv-schema`, and `osv.dev/bindings/go`). Thus **OSV POST bodies are genuinely absent** -> **VERIFIED**.
    - Out of **`612`** `/v3/projects/` GET entries, `1` is `null` (HTTP `404`), `80` are HTTP `200` dicts without `scorecard`, and **`531` contain non-empty `scorecard.checks[]` arrays** (`14` checks each, `531` distinct `scorecard.repository.name` repositories, `0` case-folded URL collisions).
- **Expected vs. Actual:** The original drafts asserted `0` Scorecard `checks[]` arrays existed because `deps.dev /v3/projects` omitted them. In reality, `deps.dev /v3/projects` embeds full `checks[]` arrays inside Tier-2 `data/api_cache.json` (`531` cached entries); only processed `data/raw/*.json` outputs dropped `checks[]` because `scripts/run_benchmark.py` and `scripts/recover_graphs.py` extracted only `overallScore`.
- **Resolution Applied:** Revised `research-proposal.md`, `evidence-map.md`, `methodology.md`, `12-week-work-plan.md`, and [`CORRECTION-CHANGELOG.md`](CORRECTION-CHANGELOG.md).

---

### 2. PURL-less SBOM Component Breakdown
- **Verdict:** **VERIFIED**
- **Exact Files:** `16` Tier-2 `data/sboms/*.cdx.json` files (`syft@1.57.2`, CycloneDX `specVersion: "1.7"`), [`research-proposal.md`](research-proposal.md), [`evidence-map.md`](evidence-map.md).
- **Independent Recalculation:**
  - `library`: `5,868` (`135` missing PURL = `2.30%`)
  - `application`: `243` (`0` missing PURL = `0.00%`)
  - **`library + application`**: **`6,111`** (**`135` missing PURL = `2.2091%` -> `2.21%`**)
  - `file`: `908` (`908` missing PURL = `100.00%`)
  - `machine-learning-model`: `2` (`2` missing PURL = `100.00%`)
  - **Combined total**: **`7,021`** (**`1,045` missing PURL = `14.8839%` -> `14.88%`**).

---

### 3. GUAC Explicit vs. Heuristic Edges & Go `CertifyVuln` Reproduction
- **Verdict:** **VERIFIED** *(with **NOT REPRODUCIBLE** boundary noted for clean Tier-1 clones lacking `guac/blobstore/`)*
- **Exact Inputs, Commands & Snapshot Versions Observed in `damanknows/bear-risk-pilot`:**
  - **Compose stack ([`guac/guac-postgres-compose.yaml`](https://github.com/damanknows/bear-risk-pilot/blob/add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab/guac/guac-postgres-compose.yaml)):** `ghcr.io/guacsec/guac:v1.1.0` (`guacgql`, `guacingest`, `guaccsub`, `guaccollect deps_dev`, `guacone certifier cd`), `docker.io/library/postgres:16`, `docker.io/library/nats:2.9.17-alpine`.
  - **Export script & queries:** [`guac/run_queries.fish`](https://github.com/damanknows/bear-risk-pilot/blob/add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab/guac/run_queries.fish) posting [`guac/queries.gql`](https://github.com/damanknows/bear-risk-pilot/blob/add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab/guac/queries.gql) operations (`IngestedPackages`, `IsDependencyEdges`, `CertifyVulnOSV`, `Scorecards`) to `http://localhost:8080/query` -> [`guac/outputs/01..04.json`](https://github.com/damanknows/bear-risk-pilot/tree/add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab/guac/outputs).
  - **Ingested blobs vs. disk `ingest_sample/`:** Tier-2 `.gitignored` `guac/blobstore/` preserves base64-wrapped CycloneDX `1.5` envelopes for `ossf__scorecard` (`1,032` components), `fastapi__fastapi` (`250`), and `FasterXML__jackson-databind` (`46`), whereas `guac/ingest_sample/*.cdx.json` on disk holds overwritten CycloneDX `1.7` files (`46`, `250`, `1,032` components).
- **Independent Recalculation of `guac/outputs/*.json`:**
  - `01_ingested_packages.json` (package names by `type`): `golang: 618`, `pypi: 168`, `maven: 36`, `github: 66`, `guac: 123`.
  - `02_is_dependency.json`: **`2,136`** total `IsDependency` edges = **`728`** (`dependency data collected via deps.dev`) + **`317`** (`CDX BOM Dependency`) = **`1,045` explicit (`48.92%`)**, plus **`1,091` heuristic (`51.08%`)** (`top-level package GUAC heuristic connecting to each file/package`).
  - `03_certify_vuln.json`: **`1,163`** `CertifyVuln` records; **`761`** `golang` records, of which **`126`** have package name `"stdlib"` or `"go"`.
  - `04_scorecards.json`: **`115`** Scorecard nodes.
- **Reproducibility Boundary:** Committed `guac/outputs/*.json` reproduce all analytical counts deterministically offline, whereas re-running `guaccollect files` requires restoring `1.5`-pinned SBOMs (`-o cyclonedx-json@1.5`) and starting the Docker Compose stack (**NOT REPRODUCIBLE** in a static Tier-1 Git-only clone).

---

### 4. Statistical Formulas, Units of Analysis & Independence Assumptions
- **Verdict:** **NEEDS CORRECTION** (resolved in updated [`methodology.md`](methodology.md) and [`research-proposal.md`](research-proposal.md))
- **Confirmed Gaps:** Original documents named Wilson 95% confidence intervals, Lorenz curves, Gini coefficients, and normalized HHI without explicit equations, $M \le 1$ / zero-exposure guards, or unit-level independence assumptions.

---

### 5. Repository-Level Clustering vs. Ordinary Wilson Intervals
- **Verdict:** **NEEDS CORRECTION** (resolved in updated [`methodology.md`](methodology.md) and [`research-proposal.md`](research-proposal.md))
- **Confirmed Defect:** Applying ordinary i.i.d. Wilson CIs to `package_version` denominators or shared-dependency RQ2 rates violates independence ($\rho = 1$ within repository clusters). Resolved by reserving Wilson strictly for independent single-observation-per-repo rates and designating repository/root **cluster bootstrap** ($B = 10{,}000$, fixed seed `20270118`) as the primary CI method for nested/shared statistics.

---

### 6. Weak-Package Definitions: Primary vs. Sensitivity Labeling
- **Verdict:** **NEEDS CORRECTION** (resolved in updated [`methodology.md`](methodology.md) and [`research-proposal.md`](research-proposal.md))
- **Confirmed Ambiguity:** Original drafts left `Governance-Weak`, `Control-Weak`, and `Advisory-Exposed` co-equal and mismatched `< 4.0` against `bear-risk-pilot`'s `< 5.0`. Resolved by prespecifying **`Governance-Weak (Scorecard < 5.0)`** as Primary and marking `< 4.0`, `< 3.0`, `Control-Weak`, `Advisory-Exposed`, and composite triggers as Sensitivity Alternatives.

---

### 7. Separate Representations & Denominators for Missingness States
- **Verdict:** **NEEDS CORRECTION** (resolved in updated [`methodology.md`](methodology.md) and [`research-proposal.md`](research-proposal.md))
- **Confirmed Defect:** Original `methodology.md` merged Scorecard `-1` (`INCONCLUSIVE` inside `200 OK`) and HTTP transport failures into `inconclusive_or_error`. Resolved by defining all seven mutually exclusive states (`PASS`, `FAIL`, `INCONCLUSIVE`, `CHECK_MISSING`, `PROJECT_NOT_FOUND`, `TRANSPORT_OR_API_ERROR`, `EXCLUDED`), exact additive denominators summing to $N_{\text{total sampled}}$, and separate **Failure Rate** vs. **Evaluability Rate**.

---

### 8. GitHub Links, Commit SHAs, Attribution & Upstream Status
- **Verdict:** **VERIFIED** *(with `/pull/3361` URL fix & temporary `/tmp` note)*
- **Live Verified (`gh api` on `2026-12-12`):**
  - `damanknows/bear-risk-pilot` (`public`, `main`): commits `0d191a7a80680e6c9d48c5bb180c639d87668845`, `8ecfbe90a667d2199f5a835f55ddeaa55b4482cc`, `add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab` (`22/22` offline tests verified `2026-12-12`).
  - `damanknows/wg-bear` branch `fix/osv-querybatch-pagination`: commit `3230f17a97ed0151bdf505b5346de4a6a7263d75` (author `damanknows`, `2026-12-11T21:46:50Z`, `DCO` signed; `89/89` tests ran prior to reboot clearing `/tmp`; reproducible by cloning fork branch).
  - `ossf/wg-bear#40`: **OPEN** (`head: 939293b78d358f42e98ada4b4a0b98153eeb169e`, `charantejguniganti`, `2026-12-11T21:27:25Z`); applicant comments `#7599523496`, `#7636481211`, `#7637891313` verified.
  - `ossf/wg-bear#87`: **OPEN** (`head: 2f02151f9af691cb771f10d8a5b2c63927521855`, `Shivam Pal`, `2026-12-11T23:16:55Z`); applicant comment `#7638239139` verified.
  - `charantejguniganti/wg-bear#3`: **OPEN** on contributor fork (`head: 16357c2b75dc6a166c183cab2ecc00d4659db66d`, `charantejguniganti`, `2026-12-11T22:24:42Z`).
  - Fixed `https://github.com/guacsec/guac/pull/3361` in `sources.md` (`OPEN` PR created `2026-12-08T06:28:09Z`).

---

### 9. Official `ossf/wg-bear` vs. Contributor Forks
- **Verdict:** **VERIFIED**
- Official `ossf/wg-bear` is consistently distinguished from `damanknows/bear-risk-pilot`, `damanknows/wg-bear`, and `charantejguniganti/wg-bear#3`, and upstream commits `939293b` (`@charantejguniganti`) and `2f02151` (`@Shivampal157`) are strictly attributed to their authors.

---

### 10. `deps.dev` Retirement & Data-Source Alternatives
- **Verdict:** **VERIFIED**
- **Primary Sources Verified (`2026-12-12`):** Open Source Insights Blog (`https://blog.deps.dev/graph-deprecation/`, **published December 4, 2026**) and `https://github.com/google/deps.dev/issues/427` (**opened December 3, 2026**, `state: open`): new graphs cease **December 14, 2026**, existing API graphs sunset **May 20, 2027**, `bigquery-public-data.deps_dev_v1` retains history, and `GetRequirements` continues.

---

## Correction Closeout Ledger (`2026-12-12`)

All five targeted methodological and factual corrections raised in Sections 1–10 above have been applied across `research-proposal.md`, `methodology.md`, `evidence-map.md`, `12-week-work-plan.md`, and `sources.md` without modifying `damanknows/bear-risk-pilot` (`add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab`). See [`CORRECTION-CHANGELOG.md`](CORRECTION-CHANGELOG.md) for the complete diff ledger and open mentor-sign-off items.
