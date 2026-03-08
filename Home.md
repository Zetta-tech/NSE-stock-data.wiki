<div align="center">

# 📈 NSE Stock Scanner

**Real-time breakout detection for the National Stock Exchange of India.**

Monitor your watchlist and every Nifty 50 constituent — get instant alerts the moment a stock breaks out.

[![Next.js](https://img.shields.io/badge/Next.js_14-black?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Redis](https://img.shields.io/badge/Upstash_Redis-DC382D?logo=redis&logoColor=white)](https://upstash.com/)
[![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)](https://vercel.com/)

---

</div>

## 🗺️ Wiki Navigation

<table>
<tr>
<td width="50%" valign="top">

### 🏗️ [[Architecture]]
System design, file layout, data flow diagram, persistence layer, caching strategy, auth model, and deployment topology.

### 🔔 [[Alerts]]
All 8 alert types with detection logic, baseline computation, data sources, stale suppression, lifecycle flow, and dedup strategy.

### 🔌 [[API Capability Map|API-Capability-Map]]
NSE API methods currently in use, available unused endpoints for future alerts, rate limiting, and data freshness windows.

</td>
<td width="50%" valign="top">

### 🛠️ [[Development]]
Dev commands, environment variables, market hours, Redis keys, Vercel deployment steps, and testing setup.

### 📐 [[Code Standards|Code-Standards]]
Client vs server components, security rules, browser API guards, rendering/hydration, data fetching, and caching patterns.

### 🤖 [[AI Constraints|AI-Constraints]]
Agent code style rules, file layout conventions, restrictions, persistence pattern template, testing, and API route pattern.

</td>
</tr>
</table>

---

## ⚡ Quick Start

```bash
git clone https://github.com/Zetta-tech/NSE-stock-data.git
cd NSE-stock-data && npm install
cp .env.example .env   # fill in credentials
npm run dev             # → http://localhost:3000
```

> [!TIP]
> Full setup instructions with environment variables are in the [README](../blob/main/README.md#getting-started).

---

## 🔗 Quick Links

| | Link | Description |
|---|------|-------------|
| 📖 | [**README**](../blob/main/README.md) | Project overview, features, tech stack, getting started |
| 📋 | [**AGENTS.md**](../blob/main/AGENTS.md) | Step-by-step checklist for implementing new alert types |
| 🆕 | [**Request an Alert**](../issues/new?labels=agent:create-alert) | Open a GitHub Issue to create a new alert via AI |

---

<div align="center">
<sub>Built for daily market monitoring on the NSE 🇮🇳</sub>
</div>
