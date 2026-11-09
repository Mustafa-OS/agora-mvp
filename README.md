# 🏀 Agora

**What if fans could invest in athletes, not just bet on them? Agora is a prototype marketplace where an athlete's brand is scored, priced and traded like a stock.**

**[▶ Try the live demo](https://mustafa-os.github.io/agora-mvp/)** · Stanford ENGR145 venture project · JavaScript · Python

> **Educational prototype with simulated trading. It is not a real exchange.** All prices come from the model, all money is simulated, and nothing here is a security, an offer or investment advice.

![Athlete page: career fair-value history and trade panel (OAP I NBA demo build)](docs/img/player-page.png)

*An athlete page from the first build (OAP I), which priced 17 real NBA careers season by season.*

## At a glance

- 🎓 Built at **Stanford** (ENGR145, Technology Entrepreneurship) by an international student team. **I'm a co-founder and led the algorithm design**: the engine that turns an athlete's stats, age and fitness into a fair price.
- 📊 **Agora Score:** every athlete rated 0–100 on six published factors (production, availability, recruiting, audience, commercial, runway).
- 💹 **A working market:** 23 athletes listed like stocks, live prices, news events that move them, ETF-style baskets, a portfolio, and a tamper-evident trade ledger (SHA-256 hash chain).
- 🛡️ **Safety rules enforced in code:** under-18 athletes can never be priced or traded, and a 20-check test harness blocks any release that breaks this.
- 📦 **Zero dependencies:** plain HTML/CSS/JS front end and a standard-library Python pipeline.

## The idea

Fans can bet on athletes but can't invest in them. Agora's idea: an athlete sells a minority stake in their personal brand (the company that holds their sponsorship and endorsement income), and fans buy shares in its future.

A transparent valuation engine suggests a **fair price**. The market then sets the actual price, so every athlete shows a premium or discount to fair value. Prices react to news: draft declarations, injuries, breakout games.

## How the pricing works

1. **Score:** each athlete gets an Agora Score from six weighted factors: production 30%, availability 20%, recruiting 20%, audience 15%, commercial 10%, runway 5%.
2. **Price:** only the part of the score above a "replacement-level" player earns value, on a convex curve, so stars are worth disproportionately more.
3. **Simulate:** a deterministic market simulation generates a season of daily prices, with 3–5 labelled news events that jump the price.
4. **Trade:** your trades set the last-traded price, so you can see the market disagree with the model.

<details>
<summary><b>Everything the MVP implements</b></summary>

The current build (the "OAP II" milestone) is a fully client-side simulation of the product mechanics, focused on high-school, college and G League basketball:

- **Market board** — 23 athletes across three tiers, listed like equities with token symbols, prices, sparklines and a live ticker. College and G League rosters are real players with approximate public season lines; every high-school athlete is **fictional** — no real minor appears on the platform.
- **Agora Score** — each athlete is scored 0–100 on six weighted dimensions: production (30%), availability (20%), recruiting (20%), audience (15%), commercial (10%) and runway (5%). Weights are fixed and published on the in-app Methodology page.
- **Pricing engine** — a replacement-surplus convex curve converts score into a suggested fair value: only score above replacement level earns a price. A deterministic market simulation (low-volatility walk with mean reversion) then generates a season of daily closes plus an intraday series, punctuated by 3–5 labelled news events that gap the price.
- **The engine suggests, the market decides** — your trades set the last-traded price locally, and each athlete shows their premium or discount to fair value.
- **Baskets** — ETF-style multi-athlete units cut by school, class year, position and level (e.g. a Duke basket, the freshman class, a Guards index), priced off members' last trades.
- **Portfolio and ledger** — holdings with average-cost tracking, and every trade appended to a hash-chained settlement ledger (real SHA-256 via WebCrypto, running locally in the browser) with one-click chain verification.
- **Compare and athlete pages** — radar charts across the six dimensions, score breakdowns, season lines, audience/commercial metrics and a price chart with 1D/1W/1M/season ranges.
- **Market Rush** — a 90-second accelerated trading game used in live demos.
- **Safeguards as invariants** — under-18 athletes are analytics-only: no price, no token, no trading. `data/validate_model.py` asserts these rules (alongside board-shape and pricing sanity checks) and any failure blocks shipping.

An earlier build (the "OAP I" milestone, preserved in git history) priced **17 real NBA careers** season by season from public statistics, with a Time Machine that backtested "invest $X in this athlete in that season" against the S&P 500. The screenshots on this page are from that build; the standalone NBA valuation model lives in [nba-player-valuation](https://github.com/Mustafa-OS/nba-player-valuation).

</details>

![Baskets page: flagship index, blue chip and growth baskets (OAP I NBA demo build)](docs/img/baskets.png)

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

## Run it

```bash
python3 data/build_data.py       # rebuild docs/data/players.js (deterministic, no network)
python3 data/validate_model.py   # run the 20 model/safeguard checks
python3 -m http.server -d docs 8000   # then open http://localhost:8000
```

## About

Team venture project for ENGR145S, Stanford Summer Session 2026, presented at the OAP I and OAP II milestones. **Mustafa Suleman: co-founder, lead of algorithm design** (valuation engine and market simulation). The standalone NBA valuation model is in [nba-player-valuation](https://github.com/Mustafa-OS/nba-player-valuation).

---

<sub>Built by <b>Mustafa Suleman</b>, MEng Design Engineering, Imperial College London · <a href="https://github.com/Mustafa-OS">More projects</a> · <a href="https://www.linkedin.com/in/mustafaosuleman/">LinkedIn</a></sub>
