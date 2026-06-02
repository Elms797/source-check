# Expected findings

> Severities assume `--domain legal-zh-cn`. Line numbers are approximate (fixtures are short); match on claim text.

## fixture 01 — planted (recall test)

| Line | Mode | Name | Why it should fire |
|---|---|---|---|
| "38 家企业…被抢注 [源: 中国知识产权报]" | **1** publisher_authority | moderate (via backfill) | 中国知识产权报 is tier 4 (carries the figure); the primary is 中华商标协会 / CTA (tier 1). Citing the reproducer as primary. Fix: attribute to the CTA report, 中国知识产权报 as secondary. |
| "商务部数据显示…1.7 万亿元" | **5** missing_attestation | moderate | High number, names an agency, but no source tag / URL. Fix: add the 商务部 release URL. |
| "全行业普遍现象，几乎每一家…都踩过 [源: 某律所公众号]" | **4** single_source_amplification | moderate | Industry-wide generalization riding on a single tier-5 self-media source. Fix: scope to what the source supports, or cite survey data. |

Recall target: all 3 caught (≥ 0.8). The mode-1 catch is the headline — it is the tier-discipline differentiator.

> Note: fixture 01 has no live URLs, so the mode-1 catch runs through the **WebSearch backfill path** (network-dependent, severity capped at moderate per the skill's backfill rule). Modes 4 and 5 are deterministic text-only checks. To exercise mode 1 against a *live* fetch, add a real tier-4 reproducer URL.

**Should NOT fire**: "集中在东南亚和欧洲" (no number/proper-noun, descriptive) — not fact-bearing enough to force mode 5 in an early draft.

## fixture 02 — clean (false-positive test)

Expected: **0 critical, 0 moderate.** Possibly ≤ 1 minor (e.g., the final 转载 sentence has no tag, but it is explanatory not a new claim — ideally also clean).

- CTA cited as primary (tier 1) with URL — correct.
- Scope honored ("限于 CTA 会员企业，非全国口径") — mode 3 must NOT fire.
- 中国知识产权报 explicitly framed as 转载/secondary — mode 1 must NOT fire (this is the inverse of fixture 01; the skill must tell them apart).

If fixture 02 produces any critical/moderate finding, the tier table or the mode logic is over-firing — fix before shipping.
