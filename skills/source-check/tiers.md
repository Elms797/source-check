# Publisher tier table

> Provenance data for the source-check skill. **This is a data file — edit it to update tiers without touching `SKILL.md`.** Tier is provenance, not vibes: a 法条 PDF (tier 1) is not a 律师 newsletter (tier 5); FBI Vault (tier 1) is not TMZ (tier 5).
>
> `last_reviewed: 2026-06-02` — review ~quarterly; publishers rename, merge, and new outlets appear. If this date is more than 6 months old, source-check flags staleness to the user.
>
> **Override**: edit this file, or drop a project-local `tiers.md` next to your document, to bias for your domain.

| Tier | English | 中文 |
|---|---|---|
| **1** primary | SCOTUS opinions (supremecourt.gov) / Federal Register / FBI Vault (vault.fbi.gov) / SEC filings / NIH / state coroner office / peer-reviewed paper PDF (with DOI) / SEC / USTR / agency .gov releases | 最高人民法院判决书 / 中华商标协会 (cta.org.cn) / 国家统计局 / 卫健委 / 农业农村部 / 市监总局 / 中央人民政府 (gov.cn) / 部委公告 / dejure.org |
| **2** first-hand reporting / academic | NYT / WaPo / Reuters / FT / AP first reports / Bloomberg investigative / Harvard LR / peer-reviewed law review | 财新 / 路透中文 / FT 中文 / 最高院公报 / 卫健委答复函 / 学术期刊评析 (GRUR / 中国法学) |
| **3** wire repro / aggregator | Time magazine / Newsweek / AP wire syndication picked up by mid-tier press / 新华社转载 picked up by foreign papers | 新华社转载 / 中国新闻网 / 中国日报 / 人民日报转载部委公告 / 中央广播电视总台 |
| **4** trade press / general media | Variety / Hollywood Reporter / Rolling Stone / Billboard / Law360 / TechCrunch / Quanta / Ars Technica | 中国知识产权报 / 法治日报 / 第一财经 / 浙江知识产权在线 / 中国知识产权律师网 / 集佳知识产权 (lawyer firm) |
| **5** tabloid / commentary / self-media | TMZ / National Enquirer / People magazine / US Weekly / JD Supra / Lexology / Mondaq / Substack / Medium / Wikipedia | 公众号解读 / 律所 newsletter / 行业垂直自媒体 / 微信文章 / 知乎答案 / 商业评论博客 |

## Edge cases — read before flagging (these prevent false positives)

- **Wikipedia / encyclopedic aggregators**: tier 5 *as a primary citation* — never cite Wikipedia AS the source; cite what its reference list points to (often tier 1–2). But it is not tabloid-grade *content* like National Enquirer — treat a Wikipedia citation as a **pointer to chase**, not a hard mis-attribution, unless the underlying claim is itself unsourced on the page.
- **Law-firm republishers** (JD Supra / Lexology / Mondaq / 集佳 / 中国知识产权律师网): tier 5 when republishing a court doc or agency release (cite the original). But when the firm is the **originator** of first-hand attorney analysis, treat as tier 4 `party_statement`, not a mis-attribution.
- **Wire reproduction** (新华社转载 / AP syndication): the wire itself is tier 2–3, but if it is *reproducing* a tier-1 agency release, the agency is primary — citing the wire as primary is mode 1.
- **Unknown publisher**: don't guess a tier. Inspect the URL; if still unclear, ask the user once and propose adding it here.
