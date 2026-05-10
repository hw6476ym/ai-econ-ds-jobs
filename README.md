# ai-econ-ds-jobs

A curated, single-page hub of **AI / ML / data-science / AI-policy** job links for someone with an
**Economics + Data Science** background, scoped to the **US** and **grad-student / new-grad** level.

**Live page:** https://hw6476ym.github.io/ai-econ-ds-jobs/

Each link runs a fresh search on the destination board — there are no stale snapshots to maintain.
The whole site is one static `index.html`, so it costs nothing to host on GitHub Pages and is easy
to fork.

## What's on the page

- **Tech-company Economist teams** — Amazon, Microsoft OCE, Uber, Airbnb, Meta, Netflix, Stripe, etc. The natural fit.
- **Applied ML / Data Science** — pre-filtered LinkedIn / Indeed / ai-jobs.net / BuiltIn / Wellfound / Otta searches.
- **Frontier AI labs** — Anthropic, OpenAI, DeepMind, MSR, Meta AI, Apple, NVIDIA, Cohere, xAI, etc.
- **AI policy & safety** — 80k Hours, Epoch AI, GovAI, RAND, CSET, Brookings, Open Phil, METR, Apollo, Redwood.
- **Quant & finance ML** — Two Sigma, Citadel, Jane Street, D.E. Shaw, HRT, Jump, AQR, etc.
- **Fellowships & residencies** — OpenAI Residency, Anthropic Fellows, MSR / Google / Meta / Apple PhD fellowships, NSF GRFP, MATS, ASTRA, RAND TASP, AAAS STPF, TechCongress.
- **Government & federal** — USAJobs (1560 series), Federal Reserve, OFR, NIST AISI, USDS / TTS.
- **Catch-all boards** — Levels.fyi, YC WAAS, EconJobMarket, NBER pre-docs, HN "Who is hiring?", Handshake.
- **Friday-morning routine** — a 30-minute weekly checklist so you stop doom-scrolling job boards.

## Why a hub instead of a scraper?

A static link page can't promise live results, but it has three properties scrapers don't:

1. **It never breaks.** No API keys, no rate limits, no rotating selectors.
2. **It's free to host** on GitHub Pages forever.
3. **The destination boards already have search.** You don't need a scraper if your link is a search URL.

A scraper would be useful for surfacing *new* postings without you clicking around. That's planned
as v2 (see below).

## Roadmap

- [x] **v1** — single static page with curated deep-links. (You are here.)
- [ ] **v2** — GitHub Actions cron job (nightly) that scrapes a small set of boards via their public
      RSS / JSON endpoints and commits a `data/new-postings.json` file. The page reads it client-side
      and shows a "new this week" panel at the top.
- [ ] **v3** — optional resume-tailoring helper: paste a JD, get a one-paragraph cover-letter draft
      that maps your econ + DS bullets to the role. Local LLM only — nothing leaves your machine.

If you want v2 sooner, open an issue.

## Local preview

```bash
# any static server works
python -m http.server 8080
# → open http://localhost:8080
```

## Contributing

PRs welcome — especially for:

- new tech-econ teams I missed,
- broken / changed search URLs,
- additional fellowships with deadlines.

Keep the page **opinionated and short**. The point is to be *less* than every job board, not more.

## License

MIT. Curate at will.
