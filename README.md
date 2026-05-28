# Source-Check Plugin

Audit a document for source-attribution problems. Catches publisher mis-attribution (e.g., citing TMZ as a tier-1 government source, or 中国知识产权报 as primary when CTA is), source-content mismatch, scope overshoot, single-source amplification, and missing attestation.

## What It Does

Claude uses this skill when asked to fact-check, review citations, audit source rigor, or check a draft before publication. Built-in tier table covers legal / academic / journalism / government domains across English and Chinese sources.

- 5 failure modes (publisher_authority / source_correspondence / scope_overshoot / single_source_amplification / missing_attestation)
- WebFetches every primary URL — does not trust training data
- Built-in tier defaults for common publishers (NYT, FBI Vault, CTA, 最高人民法院, TMZ, 中国知识产权报, etc.)
- No config to set up, no publisher registry to seed
- Use `--domain legal-zh-cn | legal-us | academic | journalism | government-docs` to bias the tier table; auto-infers from doc content if omitted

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

## License

MIT
