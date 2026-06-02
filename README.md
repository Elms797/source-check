# Source-Check Plugin

Audit a document for source-attribution problems. Catches publisher mis-attribution (e.g., citing TMZ as a tier-1 government source, or 中国知识产权报 as primary when CTA is), source-content mismatch, scope overshoot, single-source amplification, and missing attestation.

## What It Does

Claude uses this skill when asked to fact-check, review citations, audit source rigor, or check a draft before publication. Built-in tier table covers legal / academic / journalism / government domains across English and Chinese sources.

- 5 failure modes (publisher_authority / source_correspondence / scope_overshoot / single_source_amplification / missing_attestation)
- WebFetches every primary URL — does not trust training data. **WebSearch-backfills dead URLs** (gov / court anti-bot blocks, where tier-1 primaries fail to fetch most often) so the highest-value sources still get checked instead of silently dropping to "manual"
- Tier table lives in an updatable `tiers.md` (edit or override per deployment, no skill-logic change) — common publishers preloaded (NYT, FBI Vault, CTA, 最高人民法院, TMZ, 中国知识产权报, etc.), with a `last_reviewed` staleness check
- No config to set up — `tiers.md` ships preloaded; edit it only when you want to refine
- Use `--domain legal-zh-cn | legal-us | academic | journalism | government-docs` to bias the tier table; auto-infers from doc content if omitted
- `calibration/` ships a tiny recall + false-positive test set — a tier tool is only as good as its FP rate

## Usage

```
"Fact-check this draft"
"Audit the citations in this memo"
"Check sources in research_monroe.md"
"Review this article for tier mis-attributions"
"/source-check:source-check --domain legal-zh-cn <file>"
```

Output: per-finding audit with line numbers / severity / mode / suggested fix, plus a structured JSON file at `%TEMP%\{hash}_source_check.json` for downstream consumption.

## Why

Generic fact-check tools (Perplexity, NotebookLM, Exa) treat citations as flat — every source equal. This skill enforces tier discipline: a 法条 PDF (tier 1) is not the same as a 律师 newsletter (tier 5); FBI Vault (tier 1) is not the same as TMZ (tier 5). Catches when a lower-tier source is being cited as a higher-tier one, the most common AI hallucination pattern in citation-heavy writing.

## Changelog

- **1.1.0** — WebSearch backfill for dead URLs (no more silent coverage gaps on anti-bot tier-1 sources); tier table externalized to updatable `tiers.md` with staleness check + edge-case guidance (Wikipedia / law-firm republishers / wire reproduction); `calibration/` recall + FP test set.
- **1.0.0** — Initial release: 5 failure modes, WebFetch-every-URL, built-in tier table.

## License

MIT
