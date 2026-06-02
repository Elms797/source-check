---
name: source-check
description: Audit a document for source-attribution problems. 5 failure modes — publisher mis-attribution / source-content mismatch / scope overshoot / single-source amplification / missing attestation. WebFetches every primary URL (WebSearch-backfills dead ones) — does NOT trust training data. Updatable tier table (tiers.md); no config. Use when asked to fact-check, review citations, or audit source rigor.
license: Complete terms in LICENSE
---

This skill audits a draft for source-attribution problems. Use when the user asks to fact-check, review citations, audit source rigor, or check a document before publication.

## Core principle

**Primary URL = source of truth. Inline citation = reference. Corpus / fact library = cache.** NEVER trust training data to confirm a citation — WebFetch every claimed primary URL. Training data may be stale, the publisher may have renamed, the URL may have died.

Every finding MUST report `primary_url_fetched: yes | no | dead` — this is the audit trail. When `dead`, MUST classify into a `fetch_failure_sub_type` (see Failure classification below).

## Five failure modes

### 1. publisher_authority — cited publisher mis-attributed

The cited publisher is a tier-3/4/5 reproducer of a tier-1 primary. Common patterns:

- **中文**: 中国知识产权报 / 法治日报 / 第一财经 / 浙江知识产权在线 cited as tier 1 — actual primary is industry association (CTA / 中华商标协会) or 部委公告 or 法院判决书 directly. Industry-association data (CTA reports, 商务部 statistics) routinely carried by 中国知识产权报 and mis-attributed.
- **English**: TMZ / People magazine / National Enquirer / Rolling Stone / Variety cited as tier 1 — actual primary is FBI Vault (vault.fbi.gov), state coroner office, Federal Register, or SCOTUS opinion PDF.
- **Academic**: Wikipedia / Medium summary / Substack / news article cited as primary — actual primary is the peer-reviewed paper, the arXiv preprint, or the institutional dataset release.
- **Government**: trade press / law firm client alert cited as primary — actual primary is the agency .gov page.

**Detect**: WebFetch the URL, inspect page header / footer / About / domain to identify actual publisher. Compare against the cited publisher name. If cited publisher's tier (per `tiers.md`) is ≥ 3, be suspicious — actual primary is usually a tier-1 source carried by the tier-3/4 reporter.

### 2. source_correspondence — claim contradicts source content

WebFetch the URL, LLM-compare the cited sentence against the relevant passage. Severity:
- **critical** — number / date / proper noun / case number directly wrong
- **moderate** — scope shrinkage or expansion (e.g., "Chinese companies" when source says "CTA member companies")
- **minor** — wording differs but meaning preserved

**Sub-type `value_discrepancy`**: document cites two sources with conflicting values for the same fact (e.g., "4436.68 万吨 [source A]" vs "4133.94 万吨 [source B]"). Surface both with their tiers — don't prescribe which is right.

### 3. scope_overshoot — sentence overshoots source scope

Source said "CTA member companies", document says "Chinese companies". Source said "in California", document says "in the US". Source said "in 2024", document says "in recent years". Compare the sentence's quantifier / population / time-frame against the source's actual scope.

### 4. single_source_amplification

Single-source claim framed as generalized pattern ("this is universal" / "industry-wide" / "typically" / "everyone knows"). Flag when generalization framing rides on a single citation.

### 5. missing_attestation — fact-bearing sentence without source tag

Sentences with numbers / dates / proper nouns / case numbers / statute references / direct quotes that have no inline source tag and no preceding-line citation.

**Conservative**: rhetorical / reactive / metaphorical sentences are NOT fact-bearing. Don't flag "this is unexpected" / "the industry watches" / "people were shocked". When < 10% of the document's sentences carry tags (early-draft state), only flag the most critical missing-attestation cases (high numbers, case numbers, statute references, first-appearance proper nouns) — otherwise mode 5 fires 100+ findings and drowns mode 1/2 critical catches.

## Tier table

**Read `tiers.md` in this skill directory** for the publisher tier table — it lives there as a data file, not baked into this prompt. Why: tier is provenance, and provenance goes stale (publishers rename, new outlets appear). An external file is updatable + auditable + overridable per deployment without touching skill logic; it carries a `last_reviewed` date — if that date is > 6 months old, flag staleness to the user. If `tiers.md` is missing, degrade gracefully: infer from URL/domain (.gov / court / 官方公告 → tier 1; known wire / aggregator → 3; blog / self-media / tabloid → 5) and tell the user you are running without the table.

Claude infers each cited publisher's tier from `tiers.md` + name + URL pattern.

**Tier-shift warning**: tier-3/4/5 sources routinely *paraphrase* tier-1 primaries. Citing the paraphraser as primary is the most common mis-attribution pattern. When cited publisher is in tier ≥ 3, search for the underlying tier-1 source.

**Domain bias via flag**: `--domain legal-zh-cn | legal-us | academic | journalism | government-docs` shifts the relative weight (e.g., legal-zh-cn promotes Chinese gov + court sources; academic promotes peer-reviewed). Omit to let Claude auto-infer from doc language + content.

**Unknown publisher**: if Claude can't classify a cited publisher's tier from `tiers.md` + URL inspection, ask the user once. Don't silently default to a tier — and consider proposing a `tiers.md` addition so the next run knows it.

## WebFetch failure → WebSearch backfill, then classify

When `primary_url_fetched: dead`, **first attempt a WebSearch backfill** before giving up — because dead-on-fetch concentrates on exactly the highest-value tier-1 sources (gov / court / news anti-bot blocks), and silently dropping modes 1/2/3 there is the skill's worst failure: "0 critical" read as "clean" when the sources that mattered were never checked.

**Backfill procedure**: WebSearch the cited claim + publisher/title. If ≥ 2 independent results corroborate the actual publisher (mode 1) and/or the claim content (mode 2/3), apply those modes from the backfill, set `via_backfill: true`, and **cap severity at `moderate`** — backfill corroborates, it is not the primary. If results conflict or are insufficient, set `backfill: inconclusive` and route to manual. Always record `backfill: searched | none | inconclusive`. Don't backfill transient failures — the URL is fine, just retry.

Then classify the original failure into `fetch_failure_sub_type` (this routes the manual step when backfill was inconclusive):

- `anti_bot_403` — 403 to automated requests, URL likely live in browser. Route: backfill via search; else reviewer opens manually.
- `paywalled_login` — 401 / login wall. Route: backfill via search; else institutional access, 馆际.
- `transient_exhausted` — 429/503/529/timeout, retried 3× with exponential backoff (5s/15s/45s). Route: retry later (no backfill — URL is fine).
- `dns_fail` — domain doesn't resolve. Route: backfill via search + Wayback Machine.
- `http_5xx` — server 5xx after retries (not 529). Route: backfill if persists; else wait.
- `dead_404` — true 404/410, page genuinely gone. Route: backfill via search + archive.org.
- `unknown` — fetch failed unclear cause. Route: backfill via search; else manual diagnose.

## Procedure

1. **Read** input document. Note domain (from `--domain` flag or auto-infer from language + topic).
2. **Scan** all inline citations + fact-bearing sentences.
3. **For each citation**: WebFetch primary URL (retry on transient failures). On non-transient failure, WebSearch-backfill (see WebFetch failure section) before giving up. Apply modes 1, 2, 3 — from the fetched page, or from a corroborating backfill with `via_backfill: true` (severity capped at moderate) — and mode 4 if generalization framing detected.
4. **For each fact-bearing sentence without source tag**: apply mode 5 (with conservative override if tag density < 10%).
5. **Write** JSON output + reply text.

## Output

### JSON file

Path: `/tmp/{sha256(input)[:12]}_source_check.json` (POSIX) or `%TEMP%\{...}_source_check.json` (Windows). Always written, even when `findings: []`.

Per-finding fields: `line / severity (critical|moderate|minor) / mode (1-5) / mode_name / sub_type (optional, e.g. value_discrepancy) / primary_url_fetched (yes|no|dead) / fetch_failure_sub_type (when dead) / backfill (searched|none|inconclusive) / via_backfill (bool — finding derived from search, not the primary) / primary_url / claim_in_document (max 200 char) / source_says / url_actual / message (2-3 sentences, max 400 char) / fix_suggestion (actionable replacement, max 400 char) / tier_assessment {claimed_tier 1-5, actual_tier 1-5, claimed_publisher, actual_publisher, publisher_type}`.

Summary fields: `total_findings / severity_breakdown / mode_distribution / fetch_stats {fetched, failed, backfilled, anti_bot, paywalled, timeout, dead} / domain_used`. (`fetch_stats.backfilled` is the reply line's `backfilled=G`.)

### Reply text

First line:
```
Source-check done · N findings · severity: critical=X moderate=Y minor=Z · fetched=A failed=B backfilled=G (anti_bot=C paywalled=D timeout=E dead=F) · domain: <inferred-or-set>
```

Then findings ordered by severity → line number, each formatted as:
```
[L<n>] [<severity>] mode <N>: <mode_name>
  Claim: "<claim_in_document>"
  Cited as: <claimed_publisher> (tier <claimed_tier>) — but <actual_publisher> (tier <actual_tier>)
  Fix: <fix_suggestion>
```

Max 600 words. No preamble ("I will now check..."), no conclusion ("In summary..."). Read → fetch → write → reply.

## Strict constraints

- **WebFetch is hard requirement** for modes 1/2/3; **WebSearch backfill is the fallback** when fetch fails non-transiently. No fetch AND no corroborating backfill → no flag for those modes — route to manual and surface as a coverage gap. **Never let an unchecked source read as clean.** Failed fetches MUST surface with classification.
- **Don't trust training data** to confirm a citation. Fetch the URL.
- **Tier is provenance, not vibes.** Don't promote a tier because the claim "seems right." Tier comes from the table + URL inspection.
- **Conservative on mode 5.** Rhetorical sentences are not fact-bearing.
- **Output in user's primary language.** Chinese for `legal-zh-cn` and Chinese docs; English otherwise.

## What this skill does NOT do

- Doesn't write content — critiques what you wrote.
- Doesn't find sources for you — only catches missing or weak attestation; reviewer fills in.
- Doesn't fix the document — `fix_suggestion` is advisory.
- Doesn't enforce a citation format — user's style choice.
- Doesn't audit multiple documents in batch in a single invocation — run the skill once per document.
