# AI x Business -- Weekly Digest

Automated weekly scrape across multiple sources: HBR (latest + topic feeds + IdeaCast + Cold Call), NBER Working Papers, MIT Sloan Management Review, arXiv (econ.GN, cs.CY), and McKinsey Insights.

Filter: items must contain at least one **strong AI term** (AI, machine learning, LLM, generative AI, Copilot, agentic, etc.) and at least one **business-domain term** (organization, firm, strategy, work, management, leadership, executive, team, culture, innovation). Booster terms (digital transformation, automation, analytics, predictive) only count if a strong AI term is also present.

Top 10 items per week, ranked by keyword density x recency. Max 4 items per source for diversity. Recency window: 30 days with linear decay.

Each item is then enriched by the Claude API (claude-sonnet-4-6): a clean summary, a CAMO pillar tag, a centre angle, matched CAMO research, draft LinkedIn/X captions, and a visual concept. Every item carries an `[ ] APPROVE FOR SOCIAL` checkbox for the editorial team. A `<week>.enriched.json` sidecar is written alongside each `.md` for the downstream cluster + image steps.

Enrichment results are cached in `enrichment_cache.json`: when an item re-appears in a later run it is reused from the cache with no API call.

Runs weekly on **Monday 00:00 UTC** (Monday 7 pm CDT / 6 pm CST in Chicago).

## Recent digests

- [2026-12-15_2026-12-22](digests/2026-12/2026-12-15_2026-12-22.md)
- [2026-12-08_2026-12-15](digests/2026-12/2026-12-08_2026-12-15.md)
- [2026-12-01_2026-12-08](digests/2026-12/2026-12-01_2026-12-08.md)
- [2026-11-24_2026-12-01](digests/2026-12/2026-11-24_2026-12-01.md)
- [2026-11-17_2026-11-24](digests/2026-11/2026-11-17_2026-11-24.md)
- [2026-11-10_2026-11-17](digests/2026-11/2026-11-10_2026-11-17.md)
- [2026-11-03_2026-11-10](digests/2026-11/2026-11-03_2026-11-10.md)
- [2026-10-27_2026-11-03](digests/2026-11/2026-10-27_2026-11-03.md)
- [2026-10-20_2026-10-27](digests/2026-10/2026-10-20_2026-10-27.md)
- [2026-10-13_2026-10-20](digests/2026-10/2026-10-13_2026-10-20.md)
- [2026-10-06_2026-10-13](digests/2026-10/2026-10-06_2026-10-13.md)
- [2026-09-29_2026-10-06](digests/2026-10/2026-09-29_2026-10-06.md)
- [2026-09-22_2026-09-29](digests/2026-09/2026-09-22_2026-09-29.md)
- [2026-09-15_2026-09-22](digests/2026-09/2026-09-15_2026-09-22.md)
- [2026-09-08_2026-09-15](digests/2026-09/2026-09-08_2026-09-15.md)
- [2026-09-01_2026-09-08](digests/2026-09/2026-09-01_2026-09-08.md)
- [2026-08-25_2026-09-01](digests/2026-09/2026-08-25_2026-09-01.md)
- [2026-08-18_2026-08-25](digests/2026-08/2026-08-18_2026-08-25.md)
- [2026-08-11_2026-08-18](digests/2026-08/2026-08-11_2026-08-18.md)
- [2026-08-04_2026-08-11](digests/2026-08/2026-08-04_2026-08-11.md)
- [2026-07-28_2026-08-04](digests/2026-08/2026-07-28_2026-08-04.md)
- [2026-07-21_2026-07-28](digests/2026-07/2026-07-21_2026-07-28.md)
- [2026-07-14_2026-07-21](digests/2026-07/2026-07-14_2026-07-21.md)
- [2026-07-07_2026-07-14](digests/2026-07/2026-07-07_2026-07-14.md)
- [2026-07-06_2026-07-13](digests/2026-07/2026-07-06_2026-07-13.md)
- [2026-06-30_2026-07-07](digests/2026-07/2026-06-30_2026-07-07.md)
- [2026-06-23_2026-06-30](digests/2026-06/2026-06-23_2026-06-30.md)
- [2026-06-16_2026-06-23](digests/2026-06/2026-06-16_2026-06-23.md)
- [2026-06-09_2026-06-16](digests/2026-06/2026-06-09_2026-06-16.md)
- [2026-06-02_2026-06-09](digests/2026-06/2026-06-02_2026-06-09.md)

_Older digests in [`digests/`](digests/)._