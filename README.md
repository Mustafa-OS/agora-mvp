# Agora

Fans can bet on athletes, but they can't invest in them. Agora is a prototype marketplace where they can: each athlete's brand is scored, priced and traded like a stock.

**[Try the live demo](https://mustafa-os.github.io/agora-mvp/)** · Stanford ENGR145 venture project · JavaScript · Python

> **Educational prototype with simulated trading. It is not a real exchange.** All prices come from the model, all money is simulated, and nothing here is a security, an offer or investment advice.

![Athlete page: career fair-value history and trade panel (OAP I NBA demo build)](docs/img/player-page.png)

*An athlete page from the first build (OAP I), which priced 17 real NBA careers season by season.*

We built it as an international student team on Stanford's ENGR145 course in technology entrepreneurship. I'm a co-founder and led the algorithm design, which meant building the engine that turns an athlete's stats, age and fitness into a fair price.

## What it does

- Rates each athlete 0–100 with an Agora Score built from six published factors: production 30%, availability 20%, recruiting 20%, audience 15%, commercial 10% and runway 5%
- Runs a market of 23 athletes listed like stocks, with live prices, news events that move them, ETF-style baskets, a portfolio and a tamper-evident trade ledger (a SHA-256 hash chain)
- Never prices or trades an under-18 athlete, and a 20-check test harness blocks any release that breaks that rule
- Has no dependencies at all: a plain HTML/CSS/JS front end and a Python pipeline that only uses the standard library

## How it works

An athlete sells a minority stake in their personal brand (the company that holds their sponsorship and endorsement income), and fans buy shares in its future.

- Only the part of the score above a "replacement-level" player earns value, on a convex curve, so stars are worth disproportionately more.
- A deterministic market simulation generates a season of daily prices, with 3–5 labelled news events that jump the price.
- Your trades set the last-traded price, so every athlete trades at a premium or discount to the model's fair value.

More on the pricing, the full feature list and the code layout in [docs/DETAILS.md](docs/DETAILS.md).

## Limits

- College and G League rosters are real players with approximate public season lines. Every high-school athlete is fictional, so no real minor appears on the platform.
- It all runs in the browser. Portfolio, ledger and last trades live in `localStorage`.

## Run it

```bash
python3 data/build_data.py       # rebuild docs/data/players.js (deterministic, no network)
python3 data/validate_model.py   # run the 20 model/safeguard checks
python3 -m http.server -d docs 8000   # then open http://localhost:8000
```

## About

Team venture project for ENGR145S, Stanford Summer Session 2026, presented at the OAP I and OAP II milestones. My part was the valuation engine and the market simulation. The standalone NBA valuation model is in [nba-player-valuation](https://github.com/Mustafa-OS/nba-player-valuation).

---

<sub>Built by <b>Mustafa Suleman</b>, MEng Design Engineering, Imperial College London · <a href="https://github.com/Mustafa-OS">More projects</a> · <a href="https://www.linkedin.com/in/mustafaosuleman/">LinkedIn</a></sub>
