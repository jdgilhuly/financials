# CLAUDE.md

Guidance for Claude Code when working in this repo.

## Purpose

Build a daily HTML email digest sent to **jdgilhuly@gmail.com** that combines:

- Personal portfolio snapshot (Fidelity 401k + IRA, Charles Schwab)
- Reading list pulled from the sibling repo `../semi-analysis-analysis`
- Buy/sell recommendations and trending content from a curated list of
  analysts on X (Twitter)

This is a personal tool. The recipient is fixed (`jdgilhuly@gmail.com`).
There is no multi-user or multi-tenant requirement — keep it simple.

## Sibling repo to lean on

`../semi-analysis-analysis` is an existing scraper-and-emailer pipeline for
SemiAnalysis articles + SEC 13F filings. It already solves:

- RSS scraping + dedupe
- Article analysis
- Email rendering / sending
- State tracking (`state.json`)
- launchd scheduling (`com.semi-analysis.scraper.plist`)

**Reuse, don't reinvent.** When adding the readings section of the digest,
prefer importing or mirroring patterns from that repo over writing new
ones. Look at its `emailer.py`, `state.py`, `analyzer.py`, and
`scraper.py` for established conventions.

## Repo layout (target)

```
financials/
├── README.md
├── CLAUDE.md
├── config.py             # env, account IDs, recipient
├── main.py               # orchestrator
├── state.py              # track what's been sent
├── aggregator.py         # merge + rank sources
├── digest.py             # render HTML email body
├── emailer.py            # send via Gmail
├── brokers/
│   ├── fidelity.py       # 401k + IRA
│   └── schwab.py         # Schwab API client
├── readings/
│   └── semi_analysis.py  # bridge to ../semi-analysis-analysis
├── analysts/
│   └── x_client.py       # X API + signal extraction
└── tests/
```

## Conventions

- Python 3.11+, type hints required on public functions.
- Configuration via env vars, loaded in `config.py`. Never hardcode
  secrets or paths to credential files.
- Single recipient: `jdgilhuly@gmail.com` (live in `config.py`).
- Logging via `logging` module — match the format the sibling repo uses
  so logs read consistently across the two projects.
- Keep modules small and source-oriented (one module per data source).
- Prefer plain dataclasses / Pydantic models for transport between
  modules, mirroring `models.py` in the sibling repo.

## Source-specific guidance

### Fidelity (401k + IRA)
- No official retail API. Expect to use a session-based scraper or a
  community library; isolate all of that behind `brokers/fidelity.py`
  so the rest of the code only sees normalized `Position` / `Account`
  objects.
- Credentials: env vars only. Never log them.

### Charles Schwab
- Use the official **Schwab Trader API** (OAuth). Stash refresh token
  somewhere persistent (encrypted file or keychain) — do not store in git.
- Wrap the client in `brokers/schwab.py` and expose the same normalized
  `Position` / `Account` interface as Fidelity so `aggregator.py` is
  broker-agnostic.

### SemiAnalysis readings
- Don't re-scrape. Read the sibling repo's existing output (e.g. its
  `state.json` + `learnings.md` + `readings/` directory) so we share one
  source of truth.
- If new fields are needed, add them in the sibling repo first rather
  than duplicating scraping logic here.

### X / Twitter analysts
- Maintain a hand-curated list of analyst handles in `config.py` (or a
  small YAML alongside it).
- Use the **X API v2** with a bearer token. Pull recent tweets, filter
  for buy/sell language and ticker mentions, and surface posts that are
  rising in engagement (likes/replies-per-hour) above a threshold.
- Cache tweet IDs in `state.py` so the same tweet isn't re-surfaced.

## Email rendering

- Single HTML email — inline CSS, mobile-friendly width, no external
  assets that won't render in Gmail.
- Sections in order: portfolio summary → movers → readings → analyst
  signals → watchlist.
- Aim for "high-end newsletter" polish, not a debug dump. Pretend it's
  going to a paying subscriber.

## Scheduling

- Match the sibling repo's pattern: a launchd plist that invokes
  `python main.py` once per day.
- Keep the digest idempotent for a given day — re-running shouldn't
  send a duplicate.

## What to ask before guessing

- Which Schwab API tier / OAuth setup to assume.
- Whether Fidelity should be scraped locally with a saved session or
  driven by a community library (these have different operational
  trade-offs).
- The exact list of analyst handles to track on X.
- Send time / cadence (default to daily, early morning ET).

## What not to do

- Do not commit credentials, tokens, refresh tokens, or session cookies.
- Do not send to anyone other than `jdgilhuly@gmail.com`.
- Do not duplicate SemiAnalysis scraping logic — bridge to the sibling
  repo instead.
- Do not introduce a database. Flat-file state (JSON) is sufficient and
  matches the sibling repo.
