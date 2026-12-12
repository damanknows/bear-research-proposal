# Empirical Measurement of Scorecard Check Failures, Inherited Dependency Risk, and Shared Weak-Package Concentration

**Applicant:** Daman (`github.com/damanknows`)  
**Program:** OpenSSF LFX Mentorship — Winter–Spring 2027 (January 18 – April 9, 2027; Mentors: Ejiro Oghenekome, Sal Kimmich)  
**Target Working Group:** OpenSSF WG-BEAR (`https://github.com/ossf/wg-bear`)  
**Public Pilot Repository:** `https://github.com/damanknows/bear-risk-pilot` (`main` @ `add2cd1`)  
**Independent OSV Pagination Branch:** `https://github.com/damanknows/wg-bear/tree/fix/osv-querybatch-pagination` (`3230f17`, unmerged)

---

## 1. Research Objective and Alignment with OpenSSF BEAR

Open-source software supply-chain evaluations frequently assess repositories in isolation. OpenSSF Scorecard provides valuable project-level hygiene signals, yet an application's effective risk posture depends not only on its own controls but also on the security health of direct and transitive dependencies it inherits. Treating top-level repository scores as sufficient proxies for supply-chain health obscures structural risk propagation and shared single points of failure.

This proposal outlines a 12-week empirical study aligned directly with OpenSSF BEAR's three core research questions:

1. **Which Scorecard security checks fail most often?**
2. **How often do well-scored projects depend on weak packages?**
3. **Do many projects depend on the same weak packages?**

Rather than building a vulnerability scanner, this work treats dependency graphs, SBOM inventories, OSV advisories, and Scorecard checks as empirical measurement artifacts to deliver BEAR's four outputs: a reproducible pipeline, a versioned public dataset, a concise research report, and a final presentation.

---

## 2. Empirical Baseline: Prior Pilot Work and Disclosed Limitations

Ahead of applying, I built an exploratory pilot (`damanknows/bear-risk-pilot` @ `add2cd15`) integrating Syft (`v1.57.2`), `deps.dev`, OSV, OpenSSF Scorecard, and PostgreSQL-backed `GUAC v1.1.0`, backed by `reproducibility-manifest.json` and `22` clean-clone offline tests. Across `16` repositories spanning Go, PyPI, npm, and Maven, the pilot recorded `1,015` graph descendants (`850` scored, `165` unknown; `7/16` fallbacks) and `7,021` Syft components. Auditing that pilot and reviewing upstream work in `ossf/wg-bear` (`PR #40`, `PR #87`) and contributor fork `charantejguniganti/wg-bear#3` surfaced critical measurement boundaries:

- **SBOM identifier stratification & GUAC edge separation:** Across `7,021` Syft entries, `1,045` lacked PURLs, but `908` were `file` artifacts and `2` were `machine-learning-model` fixtures; across `6,111` `library`+`application` components, `135` lacked PURLs (`2.21%`). Local `GUAC v1.1.0` ingestion of three CycloneDX `1.5` SBOMs yielded `2,136` `IsDependency` edges (`1,045` explicit vs. `1,091` synthetic-root heuristic edges, `ossf/wg-bear#56`) and `126/761` Go `CertifyVuln` records from `stdlib`/`go`. Full container re-ingestion requires regenerating `1.5` SBOMs (`guac/blobstore/` is `.gitignored`), limiting Tier-1 clean-clone replay to the exported JSONs.
- **Cached check-level Scorecards vs. absent OSV payloads:** While summarized `data/raw/*.json` files retained only aggregate `overallScore`, the `.gitignored` cache `data/api_cache.json` preserves **`531` of `612` (`86.76%`)** `/v3/projects/` entries with full `scorecard.checks[]` arrays across `531` distinct repositories (`81` entries—`1` HTTP `404` and `80` `200 OK` without `scorecard`—lack checks). Those archived `checks[]` allow scoped retrospective inspection once timestamps and identity mappings are audited, without claiming full coverage. Conversely, `data/api_cache.json` holds **`0` archived OSV `POST` entries**, so live OSV pagination rates cannot be audited retrospectively on the `16`-repo dataset.
- **Attribution and live-validation gaps:** Review comments on `ossf/wg-bear#40` and `#87` preceded fixes authored by other contributors (`939293b`, `2f02151`, both open/unmerged). My bounded per-query OSV pagination branch (`3230f17a`, `89` offline tests on `damanknows/wg-bear`) remains unmerged and unvalidated against live OSV/GUAC endpoints.

---

## 3. Alignment with BEAR's Three Research Questions

### RQ1: Which Scorecard security checks fail most often?
- **Why it matters:** Aggregate scores mask whether ecosystems fail CI hygiene checks (`Pinned-Dependencies`, `Token-Permissions`) versus governance checks (`Branch-Protection`, `Code-Review`, `Fuzzing`).
- **Data needed & collection:** Check-level JSON payloads (`checks[]` scores `-1` and `0..10`, `date`, `scorecard.version`, commit SHA) from `api.scorecard.dev` / BigQuery plus `deps.dev` `GetProject` canonical casing recovery and retrospective audit of the `531` cached entries (alongside tracking the `81` unindexed records).
- **Analysis:** Evaluate each `(repository, check)` pair across seven mutually exclusive states: `PASS`, `FAIL` (strict `score == 0`, with `< 5` and `< 10` sensitivity), `INCONCLUSIVE` (`score == -1` inside `200 OK`), `CHECK_MISSING` (omitted in `200 OK`), `PROJECT_NOT_FOUND` (`404`/unmapped), `TRANSPORT_OR_API_ERROR` (`429`/`5xx`/timeout/invalid JSON), and `EXCLUDED`. Report **Valid-Evaluated Failure Rate** ($N_{\text{fail}} / (N_{\text{pass}} + N_{\text{fail}})$) paired with **Evaluability Rate** ($N_{\text{valid\_evaluated}} / N_{\text{total\_eligible}}$), keeping unique-repository and package-version denominators distinct (`#65`).
- **Metrics & visualisations:** Failure tables with ordinary Wilson 95% CIs strictly where single observations per repository are independent, **repository-cluster bootstrap CIs** (`B = 10,000`) for package-version/nested rates, ecosystem heatmaps, and seven-state stacked bars.
- **Limitations & community utility:** Checks reflect current `HEAD` on supported hosts and `-1` permissions limits; separating one-PR CI fixes from governance checks (`#77`) guides constructive tooling campaigns.

### RQ2: How often do well-scored projects depend on weak packages?
- **Why it matters:** High root Scorecard ratings create false assurance if critical projects inherit neglected or weakly governed transitive packages.
- **Data needed & collection:** Root Scorecards, direct (`depth=1`) and transitive (`depth>=2`) dependency graphs from native lockfiles/manifests + Syft `artifactRelationships`, normalized PURLs, repository mappings, and paginated OSV queries isolating `runtime_toolchain`.
- **Analysis:** Use **Governance-Weak (`Scorecard < 5.0`)** as the **Primary Definition**—maintaining continuity with `bear-risk-pilot` and PR `#40`—without conflating version-level OSV hits with repository scores. Pre-register **Sensitivity Alternatives**: stricter `< 4.0` / `< 3.0` cutoffs, `Control-Weak` (`Maintained == 0`, `Vulnerabilities == 0`, `Dangerous-Workflow == 0`), `Advisory-Exposed` (confirmed third-party OSV matches), and composite (`Scorecard < 5.0 OR Advisory-Exposed`). Stratify direct vs. transitive exposure across root tiers (`>= 7.0`, `4.0–6.9`, `< 4.0`) with **root-cluster bootstrap CIs** and coverage-gated `[L, U]` bounds (`LOW_CONFIDENCE` when missingness `> 20%`).
- **Metrics & visualisations:** Direct/transitive prevalence rates, `threshold_sensitivity` tables accounting for `eligible`, `partial`, and `unavailable` roots, and `[L, U]` interval plots.
- **Limitations & community utility:** Repository mapping gaps and monorepos leave residual uncertainty, and observational patterns do not imply causal risk or exploitability.

### RQ3: Do many projects depend on the same weak packages?
- **Why it matters:** Shared weak transitive dependencies create systemic blast radii where abandoning or compromising one library affects many downstream roots.
- **Data needed & collection:** Cross-project bipartite graph `(RootProject -> DependencyPURL -> MappedRepository)` built in `GUAC v1.1.0` using explicit `CDX BOM Dependency` / lockfile `IsDependency` edges only (excluding GUAC synthetic-root heuristics, `#56`).
- **Analysis & visualisations:** Compute downstream root incidence `x_i`, Lorenz curves, discrete Gini ($G$), HHI and normalized HHI ($\text{HHI}^*$, guarding $M \le 1$ / undefined zero exposure), top-`k` shares, and monorepo multiplicity per ecosystem under repository/root cluster bootstrap CIs.
- **Limitations & community utility:** Sample concentration reflects the stratified sampling frame rather than global download shares, helping OpenSSF focus audits and PRs on high-centrality packages.

---

## 4. Reproducible Pipeline Design and 12-Week Scope

Three pipeline invariants protect evidence integrity: (1) **Zero-coercion missingness** preserving distinct `INCONCLUSIVE`, `CHECK_MISSING`, `PROJECT_NOT_FOUND`, `TRANSPORT_OR_API_ERROR`, and `incomplete` OSV states; (2) **`deps.dev` retirement resilience**—because `google/deps.dev#427` (opened Dec 3, 2026) and the official blog (published Dec 4, 2026) end new resolved graphs on December 14, 2026 and sunset the graph API on May 20, 2027, graph extraction uses native lockfiles/manifests first (`go.mod`, `package-lock.json`, `uv.lock`, Maven dependency trees), retaining historical BigQuery `deps_dev_v1` snapshots and `GetRequirements` as provenance-tagged secondary layers; and (3) **immutable SHA-256 archival** excluding transient `429`/`5xx` responses from permanent cache reuse (`#71`).

Execution scales deliberately in two stages: a **24–32 root validation cohort** (Weeks 3–5, `6–8`/ecosystem) verifying live OSV pagination, check recovery, and GUAC parity end-to-end, expanding to a **120–160 root stratified corpus** (`30–40`/ecosystem) in Weeks 6–7. Weeks 1–2 freeze contracts and protocols; Week 5 completes pilot precision auditing and retrospective analysis of the `531` cached check arrays (flagging the `81` unindexed records); Weeks 8–10 execute cluster-bootstrap analysis and freeze code; and Weeks 11–12 run a cold-start reproducibility audit and deliver the final report and presentation.
