# Research Methodology: OpenSSF BEAR Supply-Chain Risk Study

---

## 1. Dataset Construction and Sampling Strategy

### 1.1 Sampling Objectives
To evaluate BEAR's three research questions without skewing solely toward foundation flagships or high-fan-out ecosystems, the dataset uses **stratified purposive sampling** paired with CONSORT attrition and BigQuery baseline comparisons.

### 1.2 Stratification & Inclusion/Exclusion Criteria
Roots are stratified across: (1) `4` ecosystems (`PyPI`, `npm`, `Go`, `Maven`), (2) `3` size/activity tiers (small/solo-maintainer `#77`, mid-tier active, flagship), (3) `3` baseline Scorecard tiers (`< 4.0`, `4.0–<7.0`, `>= 7.0`), (4) dependency footprint (`0`, direct-only, transitive `depth >= 3`), and (5) manifest completeness (pinned lockfiles vs. unpinned manifests). Non-archived public GitHub repositories resolvable at a pinned release/commit SHA are included; empty/doc-only repos, redundant mirrors, and multi-gigabyte unbuildable monorepos are logged in `sampling_exclusions.json`. Workspace fixtures (`file`, `machine-learning-model`) and `runtime_toolchain` (`stdlib`/`go`) remain excluded from third-party dependency denominators.

### 1.3 Two-Stage Sample Sizing & Bias Disclosure
- **Stage 1 Validation Cohort (`24–32` roots; `6–8`/ecosystem):** Stress-tests live OSV pagination, monorepo attribution, and `GUAC v1.1.0` ingestion with 100% manual inspection (Weeks 3–5). Also audits the `531 / 612` cached check arrays (`86.76%`) in `bear-risk-pilot`'s Tier-2 `data/api_cache.json` (`81` unindexed: `1` `404` + `80` HTTP `200` without `scorecard`).
- **Stage 2 Scaled Mentorship Corpus (`120–160` roots; `30–40`/ecosystem):** Balances `>= 30` independent root clusters per ecosystem against 12-week API, verification, and reproducibility constraints—explicitly framed as a stratified sample, never an ecosystem-wide census.

Every release publishes a CONSORT attrition ledger (`candidates -> eligible -> cloned -> resolved -> Scorecard evaluated -> GUAC ingested`) and benchmarks sampled Scorecard distributions against OpenSSF Scorecard BigQuery population baselines.

---

## 2. Collection Pipeline Architecture & `deps.dev` Transition

1. **Discovery & Pinning:** Pin release/commit SHA and `deps.dev` `SOURCE_REPO` (preferring `SLSA_ATTESTATION`).
2. **Syft SBOMs (`>= v1.57.2`):** Store archival CycloneDX (`1.7`) plus `cyclonedx-json@1.5` inputs for local `GUAC v1.1.0`.
3. **PURL Normalization:** Apply `purl-spec` rules (`golang`/`github`/`pypi` canonicalized; case-sensitive `maven`/`npm` preserved); separate `library`+`application` from `file`/`machine-learning-model`.
4. **Dependency DAG (`deps.dev` Retirement Resilience):** Per Google's blog (published **Dec 4, 2026**) and `google/deps.dev#427` (opened **Dec 3, 2026**), new resolved `GetDependencies` graphs stop **Dec 14, 2026** and the graph API sunsets **May 20, 2027**, while historical BigQuery `deps_dev_v1` tables and direct `GetRequirements` continue. Therefore: *Tier 1* extracts resolved graphs from native lockfiles/manifests (`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`/`poetry.lock`, `go.mod`/`go mod graph`, `mvn dependency:tree`) + Syft `artifactRelationships`; *Tier 2* retains historical `deps.dev` / BigQuery baselines strictly tagged `edge_source="depsdev_archive"`; *Tier 3* marks unresolved trees `flat_unknown_depth` / `unavailable`, never `0` dependencies. Directory scans remain isolated (`syft_workspace`).
5. **Check-Level Scorecards:** Query `api.scorecard.dev` + `deps.dev` `GetProject` canonical casing recovery, storing verbatim `checks[]`, `date`, and `scorecard.version`.
6. **Bounded Paginated OSV (`POST /v1/querybatch`):** Batch `<= 100` PURLs; isolate per-entry errors; follow per-query `page_token` loops (cycle detection, `max_pages = 20`); persist raw `.req.json` / `.resp.json`; emit `ok`, `incomplete` (retaining confirmed IDs), or `unknown`.
7. **Attribution & Toolchain Separation:** Map PURLs to canonical repos with confidence tiers (`verified_exact`, `canonical_casing`, `monorepo_shared`, `ambiguous`, `unmapped`) and isolate `runtime_toolchain`.
8. **GUAC `v1.1.0` Ingestion & Verification:** Ingest normalized `PackageInput`, guarded `checks[]`/RFC3339 Scorecards, and positive `ok`/`incomplete` `CertifyVuln` records; separate explicit edges from GUAC heuristic links (`#56`).
9. **Persistence & Retry Safety:** Exponential backoff (`429`/`5xx`, respecting `Retry-After`), SHA-256 content-addressed archival excluding transient failures from permanent cache reuse (`#71`), and JSON-Schema `reproducibility-manifest.json`.

---

## 3. Analysis Methodology & Explicit Statistical Equations

### 3.1 Seven-State Scorecard Taxonomy & Additive Denominators (**RQ1**)
Under OpenSSF Scorecard's JSON schema, individual checks report integer scores in `0..10` or `-1`. Each `(repository, check_name)` pair is assigned to exactly one mutually exclusive state under a prespecified pass rule (`FAIL`: strict `score == 0`, with sub-threshold `< 5` and `< 10` sensitivity; `PASS`: score meeting threshold):

1. `PASS` ($N_{\text{pass}}$): valid evaluated check passing threshold.
2. `FAIL` ($N_{\text{fail}}$): valid evaluated check failing threshold.
3. `INCONCLUSIVE` ($N_{\text{inconclusive}}$): check returned `score == -1` inside a valid `200 OK` Scorecard JSON.
4. `CHECK_MISSING` ($N_{\text{check missing}}$): `200 OK` response exists, but requested check (or `scorecard` payload) is absent.
5. `PROJECT_NOT_FOUND` ($N_{\text{project not found}}$): HTTP `404` / unmapped package repository.
6. `TRANSPORT_OR_API_ERROR` ($N_{\text{transport/API error}}$): HTTP `429`, `5xx`, network timeout, or malformed JSON.
7. `EXCLUDED` ($N_{\text{excluded}}$): prespecified exclusions (e.g., non-GitHub repository hosts).

These categories form an exhaustive additive identity per check:
$$N_{\text{total sampled}} = N_{\text{pass}} + N_{\text{fail}} + N_{\text{inconclusive}} + N_{\text{check missing}} + N_{\text{project not found}} + N_{\text{transport/API error}} + N_{\text{excluded}}$$

Defining eligible observations as $N_{\text{total eligible}} = N_{\text{total sampled}} - N_{\text{excluded}}$ and validly evaluated observations as $N_{\text{valid evaluated}} = N_{\text{pass}} + N_{\text{fail}}$:
$$\text{Failure Rate} = \frac{N_{\text{fail}}}{N_{\text{valid evaluated}}}, \qquad \text{Evaluability Rate} = \frac{N_{\text{valid evaluated}}}{N_{\text{total eligible}}}$$
Failure Rate measures failures among *validly evaluated* checks only, never across all sampled repositories; both Failure Rate and Evaluability Rate are always reported together under both unique-repository and package-version denominators (`#65`), separating one-PR CI checks from governance checks (`#77`).

### 3.2 Wilson Confidence Intervals vs. Repository-Cluster Bootstrap
For a binomial proportion $p = x/n$ with $x$ observed events among $n$ valid *independent* observations and $z = 1.96$ (nominal 95% CI):
$$\text{Center} = \frac{p + \frac{z^2}{2n}}{1 + \frac{z^2}{n}}, \qquad \text{HalfWidth} = \frac{z}{1 + \frac{z^2}{n}}\sqrt{\frac{p(1-p)}{n} + \frac{z^2}{4n^2}}, \qquad CI_{95\%} = [\text{Center} - \text{HalfWidth},\ \text{Center} + \text{HalfWidth}]$$
- **When Wilson applies:** Descriptive 95% CIs on single-observation-per-unique-repository proportions where repositories are treated as independent draws (disclosing GitHub organization/owner correlation, `#38`).
- **When Wilson is inappropriate — Cluster Bootstrap required:** Package-version RQ1 rates (`multiple packages -> same repo`, intraclass correlation $\rho = 1$), cross-root RQ2 exposure (shared transitive dependencies), and RQ3 concentration metrics violate i.i.d. independence. Therefore, **repository/root-cluster bootstrap** is the **primary inferential CI method** for all nested/shared estimates:
  - *Resampling protocol:* Resample clusters with replacement within ecosystem strata (**upstream repository clusters** for package-version RQ1; **root-project clusters** for RQ2/RQ3), retaining **every** observation belonging to each sampled cluster and recomputing the exact target ratio/index per replicate; $B = 10{,}000$ replicates with fixed PRNG seed `20270118` taking empirical `2.5%` / `97.5%` percentiles.
  - *Small-cluster & bias limits:* Bootstrap intervals do not repair selection bias or perform reliably when cluster counts per stratum are very small ($C < 20$, as in the `16`-repo `4`/ecosystem exploratory pilot).

### 3.3 Weak-Package Definitions: Primary vs. Sensitivity Alternatives (**RQ2**)
To eliminate threshold ambiguity and preserve continuity with `bear-risk-pilot` (`< 5.0`) and `ossf/wg-bear` PR `#40` (`low=5`), this study specifies:
- **Primary Operational Definition (`Governance-Weak < 5.0`):** A resolved package version whose mapped upstream repository holds a validly evaluated Scorecard aggregate strictly below `5.0` (`score < 5.0`). *Selection rationale:* Matches prior pilot/PR `#40` baselines, isolates upstream governance signals cleanly from version-specific OSV alerts, and avoids penalizing unmapped/missing Scorecards (`unknown`).
- **Prespecified Sensitivity Alternatives (Secondary):**
  1. *Alternative Aggregate Cutoffs:* `< 4.0` (stricter governance weakness) and `< 3.0` (severe threshold).
  2. *Control-Weak:* Strict `FAIL` (`0`) on critical controls (`Maintained == 0`, `Vulnerabilities == 0`, or `Dangerous-Workflow == 0`).
  3. *Advisory-Exposed (OSV):* Resolved third-party `(purl, version)` carrying confirmed OSV matches (`ok` or `incomplete` with IDs), excluding `runtime_toolchain`.
  4. *Composite Signal:* `Governance-Weak < 5.0 OR Advisory-Exposed` (matching PR `#40` sensitivity grids without conflating sources in primary tables).

Each definition carries distinct bias (`Governance-Weak` / `Control-Weak` inherit GitHub-bias and `HEAD`-commit lag; `Advisory-Exposed` undercounts packages without CVE assignments or missing `POST` pages). Direct (`depth=1`) vs. transitive (`depth>=2`) prevalence is paired with depth-decayed Scorecard posture ($w(d) = 0.5^{d-1}$) and coverage-gated intervals `[L, U]` (`LOW_CONFIDENCE` if unknown share `> 20%`).

### 3.4 Lorenz Curve, Gini Coefficient & Normalized HHI (**RQ3**)
Using explicit GUAC `IsDependency` edges only (excluding synthetic-root heuristics): let $n = M$ be the number of weak packages (under the Primary Definition, plus sensitivity across all observed dependencies with $x_i = 0$ explicit) in an ecosystem, with $x_i \ge 1$ denoting distinct sampled root repositories depending on package $i$ (sorted ascending: $x_{(1)} \le x_{(2)} \le \dots \le x_{(n)}$) and total weak-exposure edges $T = \sum_{i=1}^n x_{(i)}$.
- **Lorenz curve:** Plots cumulative population share $F_k = \frac{k}{n}$ against cumulative exposure share $L_k = \frac{\sum_{i=1}^k x_{(i)}}{T}$ for $k=0,\dots,n$ ($45^\circ$ diagonal = equal exposure across packages).
- **Discrete Gini coefficient:**
  $$G = \frac{2\sum_{i=1}^{n} i x_{(i)}}{n\sum_{i=1}^{n} x_{(i)}} - \frac{n+1}{n}$$
- **HHI & Normalized HHI:** With normalized exposure shares $s_j = x_j / T$ ($\sum_{j=1}^M s_j = 1$):
  $$\text{HHI} = \sum_{j=1}^{M} s_j^2, \qquad \text{HHI}^* = \frac{\text{HHI} - \frac{1}{M}}{1 - \frac{1}{M}} \quad \text{for } M > 1$$
  *Edge-case handling:* When $M = 1$ and $T > 0$, $s_1 = 1 \implies \text{HHI} = \text{HHI}^* = 1.0$. When $M = 0$ or $T = 0$, $G$, $\text{HHI}$, and $\text{HHI}^*$ are **undefined (`null`)**, never `0`. Compute identically over repository clusters to separate package multiplicity from monorepo concentration.

### 3.5 Required Reporting Metadata Per Metric
Every published table logs: `(1) Population`, `(2) Observation Unit`, `(3) Numerator`, `(4) Denominator`, `(5) Missing-Data Handling`, `(6) CI Method` (`Wilson` vs. `Cluster Bootstrap` vs. `Exact Bounds`), and `(7) Inference Status` (`exploratory` for `16`-repo pilot; `inferential` for `120–160`-repo Stage 2 corpus within sampling-frame limits). Observed co-occurrences never imply causal exploitability.
