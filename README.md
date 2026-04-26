# financials

Daily high-end email digest sent to **jdgilhuly@gmail.com** combining a
personal portfolio snapshot with a curated reading list of market commentary
and analyst signal.

## What it does

1. **Pulls portfolio holdings** from brokerages:
   - **Fidelity** — 401(k) and IRA
   - **Charles Schwab** — taxable / brokerage accounts
2. **Aggregates reading material** from outside sources:
   - Existing **SemiAnalysis** scraping pipeline at
     `../semi-analysis-analysis` (RSS + 13F filings)
   - **X (Twitter) API** — posts from a curated list of favorite analysts,
     filtered for buy/sell recommendations and rising-traction content
3. **Renders a single polished HTML email** and sends it to
   `jdgilhuly@gmail.com` on a schedule.

## High-level architecture

```
                ┌────────────────────────────┐
                │   scheduler (cron / launchd) │
                └──────────────┬─────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
 ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
 │  brokerages  │       │   readings    │       │   analysts   │
 │  fidelity    │       │ semi-analysis │       │   x / twitter│
 │  schwab      │       │   (sibling)   │       │   api        │
 └──────┬───────┘       └──────┬───────┘       └──────┬───────┘
        │                      │                      │
        └──────────────┬───────┴──────────────────────┘
                       ▼
              ┌────────────────┐
              │   aggregator   │  normalize, dedupe, score
              └────────┬───────┘
                       ▼
              ┌────────────────┐
              │  digest render │  HTML email template
              └────────┬───────┘
                       ▼
              ┌────────────────┐
              │    emailer     │  → jdgilhuly@gmail.com
              └────────────────┘
```

## Planned modules

| Module | Purpose |
| --- | --- |
| `brokers/fidelity.py` | Fetch 401(k) + IRA positions, balances, recent activity |
| `brokers/schwab.py` | Fetch Schwab positions, balances, recent activity (Schwab API) |
| `readings/semi_analysis.py` | Read latest digest output from `../semi-analysis-analysis` |
| `analysts/x_client.py` | X API client + analyst list + buy/sell signal extraction |
| `aggregator.py` | Merge sources, score, rank, dedupe |
| `digest.py` | Render the HTML email (portfolio summary + reading list) |
| `emailer.py` | SMTP / Gmail send to `jdgilhuly@gmail.com` |
| `main.py` | Orchestrator — single entry point invoked by scheduler |
| `config.py` | Env-driven config (API keys, account IDs, recipient) |
| `state.py` | Track what's already been sent so digests don't repeat content |

## Email layout (target)

1. **Portfolio at a glance** — total value, day change, allocation chart,
   per-account balance (Fidelity 401k, Fidelity IRA, Schwab).
2. **Movers** — biggest gainers / losers in your holdings today.
3. **Things to read** — curated list:
   - SemiAnalysis articles (new since last digest)
   - 13F filing changes from tracked funds
   - Top analyst picks from X (with link, author, why-it's-here)
4. **Watchlist signals** — tickers gaining traction across multiple sources.

## External dependencies (planned)

- Fidelity: no first-party API → likely use a session-based scraper or
  `fidelity-api` style community library; secrets in env / keychain.
- Schwab: official **Schwab Trader API** (OAuth).
- X: **X API v2** with a developer app (bearer token).
- Gmail: app password or OAuth via `smtplib` / Gmail API.

## Status

Scaffold only. No implementation yet — see `CLAUDE.md` for build guidance.

## Recipient

All digests are sent to **jdgilhuly@gmail.com**. This is the only recipient.
