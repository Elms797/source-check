# Source-Check Plugin

Audit a document for source-attribution problems. Catches publisher mis-attribution (e.g., citing TMZ as a tier-1 government source, or a trade-press article as primary when the underlying agency release is the real source), source-content mismatch, scope overshoot, single-source amplification, and missing attestation.

## What It Does

Claude uses this skill when asked to fact-check, review citations, audit source rigor, or check a draft before publication. An updatable tier table (ships preloaded) covers legal / academic / journalism / government domains.

- 5 failure modes (publisher_authority / source_correspondence / scope_overshoot / single_source_amplification / missing_attestation)
- WebFetches every primary URL — does not trust training data. **WebSearch-backfills dead URLs** (gov / court sources commonly block automated fetch) so high-value tier-1 sources still get checked instead of silently dropping to "manual"
- Tier table lives in an updatable `tiers.md` (edit or override per deployment, no skill-logic change) — common publishers preloaded (NYT, Reuters, FBI Vault, SEC, Federal Register, Law360, TMZ, etc.), with a `last_reviewed` staleness check
- No config to set up — `tiers.md` ships preloaded; edit it only when you want to refine
- Use `--domain legal-us | academic | journalism | government-docs` to bias the tier table; auto-infers from doc content if omitted
- `calibration/` ships a tiny recall + false-positive test set — a tier tool is only as good as its FP rate

## Usage

```
"Fact-check this draft"
"Audit the citations in this memo"
"Check sources in research_monroe.md"
"Review this article for tier mis-attributions"
"/source-check:source-check --domain legal-us <file>"
```

Output: per-finding audit with line numbers / severity / mode / suggested fix, plus a structured JSON file at `%TEMP%\{hash}_source_check.json` for downstream consumption.

## Example

Run on a draft that cites a tier-4 reproducer as if it were the primary source:

```
Source-check done · 3 findings · severity: critical=0 moderate=3 minor=0 · fetched=0 failed=1 backfilled=1 · domain: legal-us

[L5] [moderate] mode 1: publisher_authority
  Claim: "According to a Law360 article, the FTC fined the company $2 million in 2024"
  Cited as: Law360 (tier 4) — but the FTC press release (tier 1) is the primary
  Fix: cite the FTC release directly; Law360 as secondary commentary

(+2 more: an unsourced revenue figure [mode 5] and a single-source industry-wide claim [mode 4])
```

A reproducible recall + false-positive pair lives in `calibration/`.

## Safety & scope

Pure skill (a prompt) — **no MCP server, no shell execution, no credential access.** It reads the document you point it at, WebFetches / WebSearches the public URLs you cited to verify them, and writes one JSON report to your temp directory. It does not modify your document, install anything, or reach any service beyond the URLs already in your draft.

## Why

Generic fact-check tools (Perplexity, NotebookLM, Exa) treat citations as flat — every source equal. This skill enforces tier discipline: a statute PDF (tier 1) is not the same as a law-firm newsletter (tier 5); FBI Vault (tier 1) is not the same as TMZ (tier 5). Catches when a lower-tier source is being cited as a higher-tier one, the most common AI hallucination pattern in citation-heavy writing.

## Changelog

- **1.1.0** — WebSearch backfill for dead URLs (no more silent coverage gaps on anti-bot tier-1 sources); tier table externalized to updatable `tiers.md` with staleness check + edge-case guidance (Wikipedia / law-firm republishers / wire reproduction); `calibration/` recall + FP test set.
- **1.0.0** — Initial release: 5 failure modes, WebFetch-every-URL, built-in tier table.

## License

MIT
