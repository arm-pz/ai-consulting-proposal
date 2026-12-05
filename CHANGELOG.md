# Changelog

## 0.1.0 (2026-12-05)

- Initial release. Turns discovery notes into an ROI-led AI consulting proposal: pain ledger, three ROI buckets, headline from quoted or derived figures only, price as a share of the year-1 return, "done when" tests, build order by speed to ROI, and a drafted one-click invoice and same-day e-sign close. Drafts only.
- Method credit: Corey Ganim (@coreyganim), https://x.com/coreyganim/status/2128936375198310503, restated in our own words.
- `scripts/roi_pack.py` checks a ledger (no quote no number, assumptions out of the headline, vague tests rejected) and prints the ROI summary.
- Overlap check done against Skillsmith skills: complements `strategy-memo`, `sales-copy`, `wordsmith`, `research-brief`, `data-readout`, `solo-income-blueprint`; no existing skill covers return-priced consulting proposals. Also checked against `aeo-loss-diagnosis`, `x-growth-post` and `public-domain-match-cut`: no overlap.
- Tests: 28 script tests pass; `check_skill.py` 0 fail, 1 warn (PyYAML not installed); 11 trigger cases reviewed by hand, not executed in a live session; 8 eval prompts in `evals/evals.json`.
