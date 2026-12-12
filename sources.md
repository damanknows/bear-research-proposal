# Sources and Reference Verification Ledger

**Verification Date:** `2026-12-12` *(All GitHub repositories, APIs, PR states, and local files below were directly inspected on this date; temporary `/tmp/` worktrees cleared on restart while persistent GitHub commits remain intact.)*

---

## 1. Official OpenSSF BEAR & LFX Mentorship Sources

- **Official OpenSSF BEAR Working Group Repository (`ossf/wg-bear`):**  
  https://github.com/ossf/wg-bear *(official `README.md`, `CHARTER.md`, `CONTRIBUTING.md`, issues, and PRs — distinct from contributor forks; accessed `2026-12-12`)*
- **OpenSSF Winter–Spring 2027 LFX Mentorship Program:**  
  https://mentorship.linuxfoundation.org/ *(referenced in open `ossf/wg-bear` PR `#85`; cohort: "BEAR Mentorship Project: Measuring Inherited Supply Chain Risk Across Open Source Ecosystems", January 18 – April 9, 2027, mentors Ejiro Oghenekome and Sal Kimmich; direct project UUID URL to be inserted in portal submission; accessed `2026-12-12`)*

---

## 2. Applicant Repositories & Evidence Artifacts

- **Independent Pre-Mentorship Research Pilot (`damanknows/bear-risk-pilot` — Personal Repository):**  
  https://github.com/damanknows/bear-risk-pilot *(public, `main` @ `add2cd15ccd259c22e2136ecd0d9c7f2f3b22dab`; prior commits `0d191a7a80680e6c9d48c5bb180c639d87668845`, `8ecfbe90a667d2199f5a835f55ddeaa55b4482cc`; `22/22` offline tests verified via `make test` on `2026-12-12`)*
- **Independent OSV Pagination Implementation (`damanknows/wg-bear` — Personal Fork of `ossf/wg-bear`):**  
  https://github.com/damanknows/wg-bear/tree/fix/osv-querybatch-pagination *(commit `3230f17a97ed0151bdf505b5346de4a6a7263d75`, DCO signed-off `2026-12-11T21:46:50Z`, unmerged fork branch based on `939293b`; `89/89` offline suite verified prior to push; accessed `2026-12-12`)*

---

## 3. Upstream `ossf/wg-bear` PRs, Contributor Fork PRs & Discussions

- **PR #40 (`ossf/wg-bear` — OPEN, unmerged):** Depth-stratified inherited risk pilot (`feature/depth-stratified-risk`, latest commit `939293b78d358f42e98ada4b4a0b98153eeb169e` by `@charantejguniganti`, `2026-12-11T21:27:25Z`):  
  https://github.com/ossf/wg-bear/pull/40 *(accessed `2026-12-12`)*
  - Applicant review & follow-up comments: [#7599523496](https://github.com/ossf/wg-bear/pull/40#issuecomment-7599523496) (`2026-12-10`), [#7636481211](https://github.com/ossf/wg-bear/pull/40#issuecomment-7636481211) (`2026-12-11`), [#7637891313](https://github.com/ossf/wg-bear/pull/40#issuecomment-7637891313) (`2026-12-11`)
- **PR #3 (`charantejguniganti/wg-bear` — OPEN on contributor fork, unmerged):** Scorecard coverage comparison (`16357c2b75dc6a166c183cab2ecc00d4659db66d`, `2026-12-11T22:24:42Z`, `85` offline tests, read-only audit `2026-12-12`):  
  https://github.com/charantejguniganti/wg-bear/pull/3
- **PR #87 (`ossf/wg-bear` — OPEN, unmerged):** Version lag vs. HEAD Scorecard check (`a4deba8`, follow-up `2f02151f9af691cb771f10d8a5b2c63927521855` by `@Shivampal157`, `2026-12-11T23:16:55Z`):  
  https://github.com/ossf/wg-bear/pull/87 *(accessed `2026-12-12`)*
  - Applicant review comment: [#7638239139](https://github.com/ossf/wg-bear/pull/87#issuecomment-7638239139) (`2026-12-11`)
- **Related Official `ossf/wg-bear` Issues & Open PRs (`accessed 2026-12-12`):**
  - `#34` / PR `#85` (`OPEN`, LFX mentorship onboarding), `#38` (repository-owner clustering of unknown Scorecards), `#44` (sampling), `#45` (shared weak dependencies), `#56` (GUAC CycloneDX order & heuristic edges), `#60` (missing Scorecard bounds & root selection), `#65` (package-version vs. unique-repository Scorecard coverage), `#69` (threshold sensitivity), `#71` / PR `#76` (`OPEN`, transient HTTP caching on resume), `#73` (depth truncation), `#77` (fair reporting / solo-maintainer context), `#86` (version lag vs. HEAD Scorecard).

---

## 4. Official Tooling & Primary Dated API Sources (`accessed 2026-12-12`)

- **`deps.dev` Dependency Graph Deprecation (Dated Primary Sources):**
  - Official Open Source Insights announcement blog (**published December 4, 2026**): https://blog.deps.dev/graph-deprecation/
  - Official GitHub tracking issue (**opened December 3, 2026**, `state: open`): https://github.com/google/deps.dev/issues/427 *(Confirms cessation of new pre-computed transitive dependency graphs starting **December 14, 2026**, sunset of existing `v3`/`v3alpha` `GetDependencies` API graphs on **May 20, 2027**, indefinite historical retention in `bigquery-public-data.deps_dev_v1`, and continued availability of direct `GetRequirements` dependency data.)*
- **OpenSSF Scorecard REST API & Public BigQuery Dataset:** https://scorecard.dev/, https://api.scorecard.dev (legacy alias `https://api.securityscorecards.dev`), https://github.com/ossf/scorecard *(check scores `-1` and `0..10`; accessed `2026-12-12`)*
- **OSV API (`POST /v1/querybatch`):** https://google.github.io/osv.dev/post-v1-querybatch/ *(per-query `next_page_token` / `page_token` triggered `>1,000` vulns/query or `>3,000` batch total; accessed `2026-12-12`)*
- **Anchore Syft & Package URL (`purl-spec`):** https://github.com/anchore/syft (`v1.57.2`), https://github.com/package-url/purl-spec *(accessed `2026-12-12`)*
- **GUAC (`v1.1.0`) & CycloneDX Entry Ordering PR:** https://guac.sh/, https://github.com/guacsec/guac/pull/3361 *(OPEN PR created `2026-12-08T06:28:09Z`; accessed `2026-12-12`)*
- **Ecosyste.ms (Secondary Metadata Option):** https://ecosyste.ms/ *(license & rate-limit bounds to be confirmed during Phase 1; accessed `2026-12-12`)*
