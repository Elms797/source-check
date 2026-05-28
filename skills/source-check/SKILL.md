---
name: source-check
description: Audit a document for source-attribution problems. 5 failure modes — publisher mis-attribution / source-content mismatch / scope overshoot / single-source amplification / missing attestation. WebFetches every primary URL — does NOT trust training data. Built-in tier defaults; no config. Use when asked to fact-check, review citations, or audit source rigor.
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

**Detect**: WebFetch the URL, inspect page header / footer / About / domain to identify actual publisher. Compare against the cited publisher name. If cited publisher's tier (per table below) is ≥ 3, be suspicious — actual primary is usually a tier-1 source carried by the tier-3/4 reporter.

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

## Built-in tier table (Claude prior anchors)

Claude infers each cited publisher's tier from name + URL pattern. Default anchors:

| Tier | English | 中文 |
|---|---|---|
| **1** primary | SCOTUS opinions (supremecourt.gov) / Federal Register / FBI Vault (vault.fbi.gov) / SEC filings / NIH / state coroner office / peer-reviewed paper PDF (with DOI) / SEC / USTR / agency .gov releases | 最高人民法院判决书 / 中华商标协会 (cta.org.cn) / 国家统计局 / 卫健委 / 农业农村部 / 市监总局 / 中央人民政府 (gov.cn) / 部委公告 / dejure.org |
| **2** first-hand reporting / academic | NYT / WaPo / Reuters / FT / AP first reports / Bloomberg investigative / Harvard LR / peer-reviewed law review | 财新 / 路透中文 / FT 中文 / 最高院公报 / 卫健委答复函 / 学术期刊评析 (GRUR / 中国法学) |
| **3** wire repro / aggregator | Time magazine / Newsweek / AP wire syndication picked up by mid-tier press / 新华社转载 picked up by foreign papers | 新华社转载 / 中国新闻网 / 中国日报 / 人民日报转载部委公告 / 中央广播电视总台 |
| **4** trade press / general media | Variety / Hollywood Reporter / Rolling Stone / Billboard / Law360 / TechCrunch / Quanta / Ars Technica | 中国知识产权报 / 法治日报 / 第一财经 / 浙江知识产权在线 / 中国知识产权律师网 / 集佳知识产权 (lawyer firm) |
| **5** tabloid / commentary / self-media | TMZ / National Enquirer / People magazine / US Weekly / JD Supra / Lexology / Mondaq / Substack / Medium / Wikipedia | 公众号解读 / 律所 newsletter / 行业垂直自媒体 / 微信文章 / 知乎答案 / 商业评论博客 |

**Tier-shift warning**: tier-3/4/5 sources routinely *paraphrase* tier-1 primaries. Citing the paraphraser as primary is the most common mis-attribution pattern. When cited publisher is in tier ≥ 3, search for the underlying tier-1 source.

**Domain bias via flag**: `--domain legal-zh-cn | legal-us | academic | journalism | government-docs` shifts the relative weight (e.g., legal-zh-cn promotes Chinese gov + court sources; academic promotes peer-reviewed). Omit to let Claude auto-infer from doc language + content.

**Unknown publisher**: if Claude can't classify a cited publisher's tier from prior + URL inspection, ask the user once. Don't silently default to a tier.

## WebFetch failure classification

When `primary_url_fetched: dead`, classify into `fetch_failure_sub_type` — different failure modes route to different reviewer actions:

- `anti_bot_403` — 403 to automated requests, URL likely live in browser. Route: reviewer opens manually.
- `paywalled_login` — 401 / login wall. Route: institutional access, Sci-Hub, 馆际.
- `transient_exhausted` — 429/503/529/timeout, retried 3× with exponential backoff (5s/15s/45s). Route: retry later.
- `dns_fail` — domain doesn't resolve. Route: Wayback Machine.
- `http_5xx` — server 5xx after retries (not 529). Route: wait or report.
- `dead_404` — true 404/410, page genuinely gone. Route: archive.org.
- `unknown` — fetch failed unclear cause. Route: manual diagnose.

## Procedure

1. **Read** input document. Note domain (from `--domain` flag or auto-infer from language + topic).
2. **Scan** all inline citations + fact-bearing sentences.
3. **For each citation**: WebFetch primary URL (with retry policy on transient failures). Apply modes 1, 2, 3 — and mode 4 if generalization framing detected.
4. **For each fact-bearing sentence without source tag**: apply mode 5 (with conservative override if tag density < 10%).
5. **Write** JSON output + reply text.

## Output

### JSON file

Path: `/tmp/{sha256(input)[:12]}_source_check.json` (POSIX) or `%TEMP%\{...}_source_check.json` (Windows). Always written, even when `findings: []`.

Per-finding fields: `line / severity (critical|moderate|minor) / mode (1-5) / mode_name / sub_type (optional, e.g. value_discrepancy) / primary_url_fetched (yes|no|dead) / fetch_failure_sub_type (when dead) / primary_url / claim_in_document (max 200 char) / source_says / url_actual / message (2-3 sentences, max 400 char) / fix_suggestion (actionable replacement, max 400 char) / tier_assessment {claimed_tier 1-5, actual_tier 1-5, claimed_publisher, actual_publisher, publisher_type}`.

Summary fields: `total_findings / severity_breakdown / mode_distribution / fetch_stats / domain_used`.

### Reply text

First line:
```
Source-check done · N findings · severity: critical=X moderate=Y minor=Z · fetched=A failed=B (anti_bot=C paywalled=D timeout=E dead=F) · domain: <inferred-or-set>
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

- **WebFetch is hard requirement** for modes 1/2/3. No fetch → no flag for those modes. Failed fetches MUST surface with classification.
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
