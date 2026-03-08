<div align="center">

# 🏗️ Architecture

System design, data flow, persistence, and deployment.

</div>

---

## 🧱 Tech Stack

| Layer | Technology |
|:------|:-----------|
| ⚙️ Framework | **Next.js 14** (App Router) + React 18 |
| 📝 Language | **TypeScript** (strict mode) |
| 🎨 Styling | **Tailwind CSS 3.4** + GSAP animations |
| 📊 Data Source | [`stock-nse-india`](https://www.npmjs.com/package/stock-nse-india) v1.3.0 |
| 💾 Persistence | **Upstash Redis** (primary) + filesystem JSON (fallback) |
| ✅ Validation | **Zod** |
| 🔐 Auth | HMAC-SHA256 session cookies |
| 🧪 Testing | **Vitest** + Testing Library |
| 🚀 Deployment | **Vercel** (serverless) |

---

## 📂 File Layout

<details open>
<summary><strong>Click to expand project tree</strong></summary>

```
src/
├── app/                    # Next.js App Router
│   ├── api/                # Route handlers
│   │   ├── activity/       # Audit trail
│   │   ├── admin/          # Lockdown & session management
│   │   ├── auth/           # Login/logout
│   │   ├── alert-requests/ # AI alert builder (POST creates GitHub Issue)
│   │   ├── index/          # Nifty 50 index value
│   │   ├── nifty50/        # Nifty 50 table + discoveries
│   │   ├── scan/           # Breakout scanner
│   │   ├── search/         # Stock symbol search
│   │   ├── state/          # Dashboard state polling
│   │   ├── stocks/         # Watchlist CRUD
│   │   └── ticker/         # Live ticker quotes
│   ├── dev/                # Dev panel page
│   ├── lockdown/           # Lockdown page
│   ├── login/              # Login page
│   ├── globals.css         # Tailwind + custom tokens
│   ├── layout.tsx          # Root layout
│   └── page.tsx            # Dashboard page
├── components/             # React components ("use client")
│   ├── dashboard.tsx       # Main orchestrator
│   ├── alert-builder.tsx   # Natural-language alert input
│   ├── alert-panel.tsx     # Alert list + notifications
│   ├── stock-card.tsx      # Individual stock card
│   ├── add-stock-modal.tsx # Stock search + add modal
│   ├── ticker-panel.tsx    # Scrolling ticker
│   ├── nifty50-rail.tsx    # Nifty 50 discovery rail
│   ├── discovery-feed.tsx  # Breakout discovery feed
│   ├── header.tsx          # App header
│   ├── scan-button.tsx     # Scan trigger button
│   └── admin-controls.tsx  # Admin panel
└── lib/                    # Server-only utilities
    ├── activity.ts         # Audit trail (ring buffer, max 200)
    ├── alert-requests.ts   # AI alert request storage (max 50)
    ├── api-stats.ts        # API call tracking
    ├── baselines.ts        # 5-day rolling baselines
    ├── github.ts           # GitHub Issue creation
    ├── lockdown.ts         # Lockdown + session epoch
    ├── logger.ts           # Structured logger
    ├── market-hours.ts     # IST market hours
    ├── nse-client.ts       # NSE API wrapper (singleton, retry)
    ├── redis.ts            # Upstash Redis singleton
    ├── scanner.ts          # Breakout detection logic
    ├── store.ts            # Watchlist, alerts, scan results
    └── types.ts            # All TypeScript interfaces
```

</details>

---

## 🔄 Data Flow

```
  🖥️ Browser
   │
   ├── /login ──→ POST /api/auth ──→ 🍪 session cookie
   │
   └── /dashboard polls /api/state every N seconds
        │
        ├── 🔔 Alert feed (color-coded cards, unread badges)
        ├── 📊 Watchlist stock cards (price, volume, breakout strength)
        ├── 📡 Live ticker (10s updates during market hours)
        └── 📋 Nifty 50 table (sortable, auto-refresh)

  POST /api/scan
   │
   └── scanMultipleStocks(watchlist)           [scanner.ts]
        └── per stock:
             ├── getHistoricalData()           [nse-client.ts] → NSE API
             ├── getCurrentDayData()           [nse-client.ts] → NSE API
             ├── analyzeBreakout()             → ScanResult
             ├── MA checks (200/100/50/5 DMA)
             ├── 52-week high check
             ├── if triggered: addAlert()      [store.ts] → 💾 Redis
             └── addActivity()                 [activity.ts] → 💾 Redis
        │
        └── ← { results, alerts, scannedAt, marketOpen }
```

---

## 💾 Persistence Layer

All stores follow the same pattern: **Redis primary → filesystem JSON fallback**.

<table>
<tr>
<th>Redis Key</th>
<th>Module</th>
<th>What It Stores</th>
</tr>
<tr><td><code>nse:watchlist</code></td><td>store.ts</td><td>User's tracked stocks</td></tr>
<tr><td><code>nse:alerts</code></td><td>store.ts</td><td>All fired alerts (deduped)</td></tr>
<tr><td><code>nse:scanResults</code></td><td>store.ts</td><td>Latest scan results</td></tr>
<tr><td><code>nse:activity</code></td><td>activity.ts</td><td>Audit trail (ring buffer, max 200)</td></tr>
<tr><td><code>nse:scan-meta</code></td><td>activity.ts</td><td>Scan metadata</td></tr>
<tr><td><code>nse:nifty50Stats</code></td><td>store.ts</td><td>Nifty 50 persistent stats</td></tr>
<tr><td><code>nse:api-stats</code></td><td>api-stats.ts</td><td>API call tracking hash</td></tr>
<tr><td><code>nse:security</code></td><td>lockdown.ts</td><td>Lockdown state + session epoch</td></tr>
<tr><td><code>nse:alert-requests</code></td><td>alert-requests.ts</td><td>Alert requests (ring buffer, max 50)</td></tr>
</table>

**Filesystem fallback** (under `data/`):

| File | Contents |
|:-----|:---------|
| `data/state.json` | Watchlist, alerts, scan results |
| `data/activity.json` | Activity events + scan meta |
| `data/alert-requests.json` | Alert requests |

> [!IMPORTANT]
> On Vercel, the filesystem is **read-only** — Redis is required in production.

---

## ⏱️ Caching Strategy

| Data | TTL | Scope |
|:-----|:----|:------|
| Historical prices | 1 day (IST date) | Per-instance (in-memory) |
| Nifty 50 snapshot | 3 minutes | Per-instance |
| Nifty 50 index | 15 seconds | Per-instance |
| Market status | 1 minute | Per-instance |
| 5-day baselines | 1 day (IST date) | Per-instance |
| API stats | Flushed on each poll | Redis (cross-instance) |

> [!NOTE]
> Outside extended hours (before 09:00 or after 16:00 IST), NSE API calls are skipped entirely — cached data is served.

---

## 🔐 Auth Model

**Two credential tiers:**

| Tier | Env Vars | Capabilities |
|:-----|:---------|:------------|
| 👤 **Regular** | `AUTH_USERNAME` / `AUTH_PASSWORD` | Full app access |
| 🛡️ **Admin** | `ADMIN_USERNAME` / `ADMIN_PASSWORD` | Full access + lockdown bypass |

**Session flow:**

1. `POST /api/auth` with `{ username, password }`
2. Server computes `HMAC-SHA256(AUTH_PASSWORD:epoch)` using `AUTH_SECRET`
3. Sets `session` cookie (httpOnly, 30-day expiry)
4. Middleware validates session cookie on every request

> [!TIP]
> Session epoch rotation invalidates all existing sessions — used during lockdown to force re-authentication.

---

## 🚀 Deployment

Vercel serverless functions — each API route runs as a separate Lambda.

- ❄️ **Cold starts** create fresh `NseIndia` instances (new cookies/session)
- ♻️ **Warm invocations** reuse existing instance
- 🚫 **No filesystem writes** on Vercel — Redis required

**Deploy steps:**

1. Set environment variables in the Vercel dashboard
2. Ensure `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` are configured
3. Push to `main` — Vercel auto-builds and deploys
