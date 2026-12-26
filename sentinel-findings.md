# sentinel-findings.md

*Written by Sentinel — WARN-tier findings.*

## [WARN] P1-claim-grounding
- **Location:** `e156-submission/paper.md:7`
- **Detail:** document states 1 quantitative effect claim(s) (e.g. '95% CI 8') but carries no resolvable source identifier (DOI/PMID/NCT/URL) anywhere - the claims are ungrounded.
- **Fix hint:** add the DOI/PMID/NCT of the source each effect estimate comes from, or run the Overmind claim-grounding witness (overmind ground) to bind each claim to a corpus record
- **Source:** F:\e156\docs\assurance-standard.md#1-citation-verification
- **When:** 2026-12-26T21:42:07.592954+00:00
