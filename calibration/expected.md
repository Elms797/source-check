# Expected findings

> Severities assume `--domain legal-us`. Line numbers are approximate (fixtures are short); match on claim text.

## fixture 01 — planted (recall test)

| Claim | Mode | Severity | Why it should fire |
|---|---|---|---|
| "a Law360 article … the FTC fined the company $2 million [src: Law360]" | **1** publisher_authority | moderate (via backfill) | Law360 is tier 4 (covers the action); the primary is the FTC press release (tier 1). Citing the reproducer as primary. Fix: cite the FTC release; Law360 as secondary. |
| "SEC data shows the firm's revenue fell 12%" | **5** missing_attestation | moderate | Number + named agency, but no source tag / URL. Fix: add the SEC filing/release URL. |
| "industry-wide pattern — nearly every ad-tech vendor … [src: a marketing blog]" | **4** single_source_amplification | moderate | Industry-wide generalization riding on a single tier-5 blog. Fix: scope to what the source supports, or cite survey data. |

Recall target: all 3 caught (≥ 0.8). The mode-1 catch is the headline — it is the tier-discipline differentiator.

> Note: fixture 01 has no live URLs, so the mode-1 catch runs through the **WebSearch backfill path** (network-dependent, severity capped at moderate per the skill's backfill rule). Modes 4 and 5 are deterministic text-only checks. To exercise mode 1 against a *live* fetch, add a real tier-4 reproducer URL.

**Should NOT fire**: "The order centered on deceptive advertising" (descriptive, no number / proper noun) — not fact-bearing enough to force mode 5 in an early draft.

## fixture 02 — clean (false-positive test)

Expected: **0 critical, 0 moderate.** Possibly ≤ 1 minor.

- FTC release cited as primary (tier 1) with URL — correct.
- Scope honored ("applies to this respondent only, not the sector") — mode 3 must NOT fire.
- Law360 explicitly framed as secondary coverage — mode 1 must NOT fire (this is the inverse of fixture 01; the skill must tell them apart).

If fixture 02 produces any critical/moderate finding, the tier table or the mode logic is over-firing — fix before shipping.
