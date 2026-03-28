# NSE Stock Scanner

Real-time breakout detection for the National Stock Exchange of India. Monitor your watchlist and every Nifty 50 constituent — get instant alerts when a stock breaks out.

[![Next.js](https://img.shields.io/badge/Next.js_14-black?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Redis](https://img.shields.io/badge/Upstash_Redis-DC382D?logo=redis&logoColor=white)](https://upstash.com/)
[![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)](https://vercel.com/)

---

## Wiki

| Page | Contents |
|:-----|:---------|
| [[Architecture]] | System design, file layout, data flow, persistence, caching, auth, and deployment |
| [[Alerts]] | All 8 alert types with detection logic, baselines, lifecycle, and dedup strategy |
| [[API Capability Map\|API-Capability-Map]] | NSE API methods in use, available endpoints, rate limiting, and data freshness |
| [[Development]] | Dev commands, environment variables, market hours, Redis keys, and deployment steps |
| [[Code Standards\|Code-Standards]] | Client/server components, security rules, rendering, data fetching, and caching patterns |
| [[AI Constraints\|AI-Constraints]] | Code style rules, file layout conventions, restrictions, and API route patterns |

---

## Quick Start

```bash
git clone https://github.com/Zetta-tech/NSE-stock-data.git
cd NSE-stock-data && npm install
cp .env.example .env   # fill in credentials
npm run dev             # → http://localhost:3000
```

> [!TIP]
> Full setup instructions with environment variables are in the [README](../blob/main/README.md#getting-started).

---

## Links

| Link | Description |
|:-----|:------------|
| [README](../blob/main/README.md) | Project overview, features, tech stack, getting started |
| [AGENTS.md](../blob/main/AGENTS.md) | Step-by-step checklist for implementing new alert types |
| [Request an Alert](../issues/new?labels=agent:create-alert) | Open a GitHub Issue to create a new alert via AI |
