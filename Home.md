# NSE Stock Scanner

[![Next.js](https://img.shields.io/badge/Next.js_14-black?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Redis](https://img.shields.io/badge/Upstash_Redis-DC382D?logo=redis&logoColor=white)](https://upstash.com/)
[![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)](https://vercel.com/)

---

## About

NSE Stock Scanner is a real-time breakout detection system for the National Stock Exchange of India. It monitors a user's watchlist and every Nifty 50 constituent continuously, firing instant alerts the moment a stock crosses a technical threshold — a breakout, a moving average touch, or a 52-week high.

Built for retail traders and technical analysts who track the Indian equity market, it removes the need to watch price feeds manually. Alerts appear on a live dashboard and can also trigger browser push notifications.

---

## How It Works

1. **Scan** — the scanner fetches live intraday data and computes per-stock technical baselines (5-day highs, 200/100/50/5-day moving averages, 52-week highs)
2. **Detect** — `analyzeBreakout()` evaluates each stock against eight alert conditions
3. **Alert** — when a condition is met, an alert is written to Redis, deduplicated by symbol + type + date, and surfaced to the dashboard in real time

Outside market hours (before 09:00 or after 16:00 IST), API calls are suppressed and the app serves the previous session's cached data.

---

## Key Capabilities

- **8 alert types** — true breakout, low breakout, 52-week high, and 200/100/50/5-day MA touches
- **Watchlist + Nifty 50** — scan your own stocks and all index constituents in one pass
- **Live dashboard** — color-coded alert cards, stock price cards, sortable Nifty 50 table, live price ticker
- **Browser push notifications** — opt-in alerts delivered even when the tab is in the background
- **AI alert builder** — open a GitHub Issue to describe a new alert type; an agent implements it automatically
- **Dual auth tiers** — regular user and admin (with lockdown bypass)
- **Redis + filesystem fallback** — runs fully locally without a Redis instance

---

## Wiki

| Page | Contents |
|:-----|:---------|
| [[Architecture]] | System design, file layout, data flow, persistence, caching, auth, and deployment |
| [[Alerts]] | All 8 alert types with detection logic, baselines, lifecycle, and dedup strategy |
| [[API Capability Map\|API-Capability-Map]] | NSE API methods in use, available endpoints, rate limiting, and data freshness |
| [[Development]] | Dev commands, environment variables, market hours, and deployment steps |
| [[Code Standards\|Code-Standards]] | Client/server components, security rules, rendering, data fetching, and caching patterns |

---

## Quick Start

```bash
git clone https://github.com/Zetta-tech/NSE-stock-data.git
cd NSE-stock-data && npm install
cp .env.example .env   # fill in credentials
npm run dev             # → http://localhost:3000
```

> [!TIP]
> Redis is optional for local development — the app falls back to filesystem JSON automatically. Full environment variable reference is in [[Development]].

---

## Links

| Link | Description |
|:-----|:------------|
| [README](../blob/main/README.md) | Project overview, features, tech stack, getting started |
| [AGENTS.md](../blob/main/AGENTS.md) | Step-by-step checklist for implementing new alert types |
| [Request an Alert](../issues/new?labels=agent:create-alert) | Open a GitHub Issue to request a new alert type via AI |
