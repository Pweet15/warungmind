# WarungMind — AI Copilot for Neighborhood Grocery Stores

Indonesia has millions of *warung sembako* — small family grocery stores that still track stock, prices and customer credit (*utang*) in a paper notebook. WarungMind gives them practical AI that runs **entirely on the phone**: no server, no API key, no monthly fee, works offline after first load.

Built for **SLAY HACKS 2026** by a first-time hackathon participant who runs a real warung sembako in Serang, Banten, Indonesia.

![WarungMind dashboard](screenshots/01-dashboard.png)

## What it does

- **7-day demand forecast** per product — Holt-style exponential smoothing blended with a least-squares trend and day-of-week seasonality learned from the store's own 14-day sales history.
- **Smart restock planner** — products ranked by stock-out risk; suggested order = forecast demand + safety stock − stock on hand, with a one-tap WhatsApp shopping list.
- **Customer credit (utang) risk score** — transparent weighted scoring from debt age, amount and repayment history, plus a polite Indonesian WhatsApp reminder draft.
- **Ask WarungMind** — an on-device intent-matching assistant (English + Indonesian) that answers from the store's live numbers: restock priorities, credit exposure, profit, weekend demand, margins.
- **AI insights & margin check** — generated alerts for stock-outs, weekend peaks, cash tied up in slow movers, and the store's profit engine.

Everything recomputes instantly when stock or sales values are edited. Data persists in the browser's local storage and never leaves the device.

## How the AI works — honestly

No cloud LLM and no fake "AI" claims. The intelligence is:

1. **Forecasting model** — exponential smoothing (level + trend) × day-of-week seasonality factors.
2. **Risk scoring** — explainable weighted scores a shopkeeper can understand and contest.
3. **Language assistant** — lightweight keyword/intent NLP over live store data; every number in every answer is computed, never invented.

## Run it

It's a single static file. Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

No build step, no dependencies, no environment variables.

## Tech

Vanilla HTML/CSS/JavaScript, Canvas charts, localStorage. Designed mobile-first for low-end Android phones, in a deep-teal / warm-cream / lime palette.

## License

MIT
