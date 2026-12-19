# Agora: more detail

The longer notes behind the [README](../README.md).

> Educational prototype with simulated trading. It is not a real exchange. All prices come from the model, all money is simulated, and nothing here is a security, an offer or investment advice.

## The idea

An athlete sells a minority stake in their personal brand (the company that holds their sponsorship and endorsement income), and fans buy shares in its future.

The valuation engine suggests a fair price and the market sets the actual one, so every athlete trades at a premium or discount to fair value. Prices also move on news like draft declarations, injuries and breakout games.

## How the pricing works

1. Score: each athlete gets an Agora Score from six weighted factors: production 30%, availability 20%, recruiting 20%, audience 15%, commercial 10%, runway 5%.
2. Price: only the part of the score above a "replacement-level" player earns value, on a convex curve, so stars are worth disproportionately more.
3. Simulate: a deterministic market simulation generates a season of daily prices, with 3–5 labelled news events that jump the price.
4. Trade: your trades set the last-traded price, so you can see the market disagree with the model.

## Everything the MVP implements

The current build (the "OAP II" milestone) is a fully client-side simulation of the product mechanics, focused on high-school, college and G League basketball:

- Market board: 23 athletes across three tiers, listed like equities with token symbols, prices, sparklines and a live ticker. College and G League rosters are real players with approximate public season lines. Every high-school athlete is fictional, so no real minor appears on the platform.
- Agora Score: each athlete is scored 0–100 across six weighted dimensions, production (30%), availability (20%), recruiting (20%), audience (15%), commercial (10%) and runway (5%). Weights are fixed and published on the in-app Methodology page.
- Pricing engine: a replacement-surplus convex curve converts score into a suggested fair value, and only the part of the score above replacement level earns a price. A deterministic market simulation (low-volatility walk with mean reversion) then generates a season of daily closes plus an intraday series, punctuated by 3–5 labelled news events that gap the price.
- The engine suggests, the market decides: your trades set the last-traded price locally, and each athlete shows their premium or discount to fair value.
- Baskets: ETF-style multi-athlete units cut by school, class year, position and level (for example a Duke basket, the freshman class, a Guards index), priced off members' last trades.
- Portfolio and ledger: holdings with average-cost tracking, and every trade appended to a hash-chained settlement ledger (real SHA-256 via WebCrypto, running locally in the browser) with one-click chain verification.
- Compare and athlete pages: radar charts across the six dimensions, score breakdowns, season lines, audience and commercial metrics, and a price chart with 1D/1W/1M/season ranges.
- Market Rush: a 90-second accelerated trading game used in live demos.
- Safeguards as invariants: under-18 athletes are analytics-only, with no price, no token and no trading. `data/validate_model.py` asserts these rules (alongside board-shape and pricing sanity checks) and any failure blocks shipping.

An earlier build (the "OAP I" milestone, preserved in git history) priced 17 real NBA careers season by season from public statistics, with a Time Machine that backtested "invest $X in this athlete in that season" against the S&P 500. The screenshots in the README and here are from that build. The standalone NBA valuation model lives in [nba-player-valuation](https://github.com/Mustafa-OS/nba-player-valuation).

![Baskets page: flagship index, blue chip and growth baskets (OAP I NBA demo build)](img/baskets.png)

*Baskets: ETF-style bundles of athletes by school, class year, position or level.*

## How it's built

```
data/build_data.py        curated rosters -> Agora Score -> fair value ->
                          deterministic market series -> docs/data/players.js
data/validate_model.py    20-check harness: legal invariants, board shape,
                          pricing sanity (exit 1 on any failure)
docs/                     dependency-free single-page app: vanilla JS,
                          hand-rolled SVG charts, hosted on GitHub Pages
docs/overlay.html         chroma-key broadcast overlay used in the demo video
```

There are no third-party dependencies anywhere: the pipeline is Python 3 standard library, and the app is plain HTML/CSS/JS. All state (portfolio, ledger, last trades) lives in `localStorage`.
