# Publisher tier table

> Provenance data for the source-check skill. **This is a data file — edit it to update tiers without touching `SKILL.md`.** Tier is provenance, not vibes: a statute PDF (tier 1) is not a law-firm newsletter (tier 5); FBI Vault (tier 1) is not TMZ (tier 5).
>
> `last_reviewed: 2026-06-02` — review ~quarterly; publishers rename, merge, and new outlets appear. If this date is more than 6 months old, source-check flags staleness to the user.
>
> **Override**: edit this file, or drop a project-local `tiers.md` next to your document, to add the publishers and domains you work with.

| Tier | Publishers |
|---|---|
| **1** primary | SCOTUS opinions (supremecourt.gov) / Federal Register / FBI Vault (vault.fbi.gov) / SEC filings / NIH / state coroner office / peer-reviewed paper PDF (with DOI) / USTR / agency .gov releases |
| **2** first-hand reporting / academic | NYT / WaPo / Reuters / FT / AP first reports / Bloomberg investigative / Harvard Law Review / peer-reviewed law review |
| **3** wire repro / aggregator | Time / Newsweek / AP wire syndication picked up by mid-tier press |
| **4** trade press / general media | Variety / Hollywood Reporter / Rolling Stone / Billboard / Law360 / TechCrunch / Quanta / Ars Technica |
| **5** tabloid / commentary / self-media | TMZ / National Enquirer / People / US Weekly / JD Supra / Lexology / Mondaq / Substack / Medium / Wikipedia |

## Edge cases — read before flagging (these prevent false positives)

- **Wikipedia / encyclopedic aggregators**: tier 5 *as a primary citation* — never cite Wikipedia AS the source; cite what its reference list points to (often tier 1–2). But it is not tabloid-grade *content* like National Enquirer — treat a Wikipedia citation as a **pointer to chase**, not a hard mis-attribution, unless the underlying claim is itself unsourced on the page.
- **Law-firm republishers** (JD Supra / Lexology / Mondaq): tier 5 when republishing a court doc or agency release (cite the original). But when the firm is the **originator** of first-hand attorney analysis, treat as tier 4 `party_statement`, not a mis-attribution.
- **Wire reproduction** (AP / Reuters syndication): the wire itself is tier 2–3, but if it is *reproducing* a tier-1 agency release, the agency is primary — citing the wire as primary is mode 1.
- **Unknown publisher**: don't guess a tier. Inspect the URL; if still unclear, ask the user once and propose adding it here.
