# Calibration set

A tiny corpus to sanity-check that source-check (a) catches the mis-attributions it should (true positives) and (b) stays quiet on correctly-cited drafts (false positives). Tier-discipline tools live or die on FP rate — an opinionated tier table that cries wolf gets uninstalled.

> **These fixtures are synthetic test cases, not real reporting.** Numbers and attributions are crafted to exercise specific failure modes. Do not cite them.

## How to validate

1. Run the skill on each fixture:
   ```
   /source-check:source-check --domain legal-zh-cn calibration/fixtures/01_planted_misattribution.md
   /source-check:source-check --domain legal-zh-cn calibration/fixtures/02_clean_correct_citations.md
   ```
2. Compare findings against `expected.md`.
3. Score:
   - **Recall** = planted issues caught / planted issues total (fixture 01). Target ≥ 0.8 on critical/moderate.
   - **False-positive rate** = spurious findings on the clean fixture (02). **Target: 0 critical, ≤ 1 minor.** A clean draft must read clean.

If a tier-table edit pushes FP up on fixture 02, that edit is too aggressive — reconsider before shipping.

## Files

- `fixtures/01_planted_misattribution.md` — known mode 1 / 4 / 5 issues planted (recall test)
- `fixtures/02_clean_correct_citations.md` — same topic, correctly cited + scoped (FP test)
- `expected.md` — per-fixture expected findings
