# Independent OpenSSF BEAR Research Proposal & Audit Package

> **Status & Disclaimer:** This repository is an **independent, applicant-created research work sample** prepared for the OpenSSF BEAR Working Group's Winter–Spring 2027 LFX Mentorship (*Measuring Inherited Supply Chain Risk Across Open Source Ecosystems*, January 18 – April 9, 2027). It is **not** an official [`ossf/wg-bear`](https://github.com/ossf/wg-bear) deliverable and **not** a mentor-approved research plan.

---

## Why This Repository Exists

This repository packages the formal research proposal, statistical methodology, 12-week execution plan, claim-to-evidence ledger, and quantitative audit developed ahead of the OpenSSF BEAR Winter–Spring 2027 mentorship. It links to the separate public empirical pilot ([`damanknows/bear-risk-pilot`](https://github.com/damanknows/bear-risk-pilot)) and an unmerged OSV pagination branch ([`damanknows/wg-bear/tree/fix/osv-querybatch-pagination`](https://github.com/damanknows/wg-bear/tree/fix/osv-querybatch-pagination)) rather than duplicating source code, large `.gitignored` API caches, SBOM archives, or local GUAC databases.

---

## Alignment with BEAR's Three Research Questions

Rather than acting as a generic vulnerability scanner, the proposed study treats OpenSSF Scorecard checks, OSV advisories, SBOMs, and dependency graphs as empirical supply-chain health signals subject to explicit uncertainty bounds:

1. **RQ1 — Which Scorecard security checks fail most often?**  
   Distinguishes seven mutually exclusive `(repository, check)` observation states (`PASS`, `FAIL`, `INCONCLUSIVE` `-1`, `CHECK_MISSING`, `PROJECT_NOT_FOUND`, `TRANSPORT_OR_API_ERROR`, and `EXCLUDED`) with paired **Valid-Evaluated Failure Rates** and **Evaluability Rates** across unique-repository and package-version denominators.
2. **RQ2 — How often do well-scored projects depend on weak packages?**  
   Prespecifies **`Governance-Weak (Scorecard < 5.0)`** as the primary weak-package rule (continuous with `bear-risk-pilot` and `ossf/wg-bear` PR `#40`), pairs it with labeled sensitivity alternatives (`< 4.0`, `< 3.0`, `Control-Weak`, `Advisory-Exposed`, composite), separates direct (`depth = 1`) from transitive (`depth >= 2`) exposure, isolates `runtime_toolchain` (`stdlib`/`go`) advisories, and reports coverage-gated `[L, U]` uncertainty bounds.
3. **RQ3 — Do many projects depend on the same weak packages?**  
   Quantifies cross-root downstream incidence on explicit `GUAC v1.1.0` `IsDependency` edges (excluding synthetic-root heuristics) via Lorenz curves, discrete Gini coefficients, HHI / normalized $\text{HHI}^*$, top-`k` concentration shares, and monorepo/repository multiplicity per ecosystem.

---

## What the Separate Pilot Demonstrates vs. What This Proposal Will Investigate

### Existing Exploratory Pilot ([`damanknows/bear-risk-pilot`](https://github.com/damanknows/bear-risk-pilot), `main` @ `add2cd1`)

All baseline metrics below were independently verified directly against raw pilot artifacts and [`FINAL-QUANTITATIVE-AUDIT.md`](FINAL-QUANTITATIVE-AUDIT.md):

- **Corpus scale & dependency fallback:** `16` repositories (`Go`, `PyPI`, `npm`, `Maven`), `1,015` dependency-graph descendants (`850` scored, `165` unknown = `53` unmapped + `112` mapped without Scorecard), with `7/16` (`43.75%`) requiring prior-version or `go.mod` fallback.
- **Component-type SBOM stratification:** `7,021` Syft `v1.57.2` CycloneDX `1.7` components (`1,045` PURL-less entries total = `908` `file` + `2` `machine-learning-model` + **`135 / 6,111` [`2.21%`]** missing PURLs across `library` + `application`).
- **Cached Scorecard checks vs. missing OSV payloads:** Derived `data/raw/*.json` outputs dropped `checks[]`, whereas the `.gitignored` Tier-2 `data/api_cache.json` cache preserves **`531 / 612` (`86.76%`)** `/v3/projects/` entries with full `scorecard.checks[]` arrays across `531` distinct repositories (`81` lack checks: `1` HTTP `404` + `80` `200 OK` without `scorecard`). Conversely, `0` OSV `POST` request/response payloads were archived (`4` positive descendants; `1,011` non-positive entries not retrospectively auditable for pagination).
- **Local `GUAC v1.1.0` 3-SBOM ingest (`ossf/scorecard`, `fastapi`, `jackson-databind`):** `2,136` `IsDependency` edges = **`1,045` explicit** (`728` `deps.dev` + `317` `CDX BOM Dependency`) + **`1,091` heuristic (`51.08%`)**; `1,163` `CertifyVuln` records (`126 / 761` Go records from `stdlib`/`go`); `115` Scorecards.
- **Reproducibility & test suites:** `bear-risk-pilot` passes `22/22` clean-clone portable tests (`make test`); independently, [`damanknows/wg-bear`](https://github.com/damanknows/wg-bear/tree/fix/osv-querybatch-pagination) (`3230f17`, unmerged fork branch) implements bounded per-query OSV pagination backed by `89/89` offline mocked tests.

### Proposed Mentorship Investigation (`12` Weeks: Jan 18 – Apr 9, 2027)

- **Durable graph collection post-`deps.dev` retirement:** Per Google's deprecation timeline (`google/deps.dev#427`, opened Dec 3, 2026; blog published Dec 4, 2026), new `GetDependencies` graph generation ceases Dec 14, 2026 and the graph API sunsets May 20, 2027. The pipeline anchors on native lockfiles/manifests (`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`/`poetry.lock`, `go.mod`/`go mod graph`, Maven trees) plus Syft `artifactRelationships`, keeping historical `deps.dev` / BigQuery `deps_dev_v1` snapshots strictly provenance-tagged.
- **Two-stage corpus & statistical inference:** Validates live OSV pagination, check recovery, and `GUAC v1.1.0` parity end-to-end on a `24–32` root cohort before scaling to a `120–160` root stratified sample (`30–40`/ecosystem), using **repository/root-cluster bootstrap** (`B = 10,000`, `seed = 20270118`) wherever observations cluster within repositories or shared dependency graphs alongside Wilson 95% CIs strictly on independent single-repo draws.

---

## Explicit Evidence Limitations & Attribution Boundaries

- **Sample generalizability:** The existing `16`-repo pilot is a non-random exploratory sample; even the proposed `120–160` root corpus represents a stratified sample rather than an ecosystem-wide census.
- **Live vs. offline validation:** Bounded OSV pagination (`3230f17`) has only mocked offline test coverage (`89/89`), not live end-to-end `api.osv.dev` / `guacone` verification yet.
- **GUAC Tier-2 replay limit:** Committed JSON exports in `bear-risk-pilot` (`guac/outputs/*.json`) reproduce analytical counts, whereas full Docker Compose container re-ingestion requires `.gitignored` `guac/blobstore/` or regenerating CycloneDX `1.5` SBOMs (not reproducible in a static clean clone).
- **Upstream separation:** All referenced upstream PRs (`ossf/wg-bear#40` @ `939293b` by `@charantejguniganti`, `ossf/wg-bear#87` @ `2f02151` by `@Shivampal157`, `#76`, `#85`, and contributor fork `charantejguniganti/wg-bear#3` @ `16357c2`) remain **open and unmerged**. Applicant reviews and independent branches are strictly separated from upstream authors' code in [`evidence-map.md`](evidence-map.md).

---

## Repository Contents

| Document | Purpose |
|---|---|
| [`research-proposal.md`](research-proposal.md) | Formal mentorship research proposal aligned with RQ1–RQ3 and BEAR deliverables |
| [`methodology.md`](methodology.md) | Sampling strategy, 9-stage pipeline, `deps.dev` transition plan, equations, and cluster bootstrap protocol |
| [`12-week-work-plan.md`](12-week-work-plan.md) | Gated Jan 18 – Apr 9, 2027 execution plan, live validation milestones, and mentor checkpoints |
| [`evidence-map.md`](evidence-map.md) | Attribution separation matrix and claim-to-evidence verification ledger |
| [`sources.md`](sources.md) | Official WG-BEAR, LFX Mentorship, PR/issue, and dated primary API citations (`2026-12-12`) |
| [`FINAL-QUANTITATIVE-AUDIT.md`](FINAL-QUANTITATIVE-AUDIT.md) | Independent 10-area quantitative and statistical audit record |
| [`CORRECTION-CHANGELOG.md`](CORRECTION-CHANGELOG.md) | Targeted pre-publication correction changelog addressing every audit finding |
| [`LICENSE`](LICENSE) | Licensing status and upstream/third-party attribution notice |
