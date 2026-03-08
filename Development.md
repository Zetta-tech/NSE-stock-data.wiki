<div align="center">

# 🛠️ Development

Commands, environment, persistence, deployment, and testing.

</div>

---

## 💻 Commands

```bash
npm run dev          # 🚀 Dev server (port 3000, requires .env)
npm run typecheck    # ✅ tsc --noEmit — must pass before any PR
npm run lint         # 🔍 ESLint
npm test             # 🧪 Vitest suite (single run)
npm run test:watch   # 👀 Vitest watch mode
```

> [!CAUTION]
> Do **not** run `npm run build` to check for errors — it breaks the local dev server. Use `npm run typecheck` instead.

---

## 🔑 Environment Variables

| Variable | Required | Description |
|:---------|:--------:|:------------|
| `AUTH_USERNAME` | ✅ | Login username |
| `AUTH_PASSWORD` | ✅ | Login password |
| `ADMIN_USERNAME` | ✅ | Admin username (can bypass lockdown) |
| `ADMIN_PASSWORD` | ✅ | Admin password |
| `AUTH_SECRET` | ✅ | Session signing key — `openssl rand -hex 32` |
| `UPSTASH_REDIS_REST_URL` | — | Upstash Redis URL (falls back to filesystem) |
| `UPSTASH_REDIS_REST_TOKEN` | — | Upstash Redis token |
| `GITHUB_TOKEN` | — | For AI alert builder (GitHub Issue creation) |
| `GITHUB_REPO` | — | Target repo for alert issues |

> [!TIP]
> Copy `.env.example` → `.env` and fill in credentials. Redis is optional locally — the app falls back to filesystem JSON.

---

## 🕐 Market Hours (IST)

| Window | Behavior |
|:-------|:---------|
| 🟢 **09:15 – 15:30** | Live trading — real-time API calls |
| 🟡 **09:00 – 16:00** | Extended — API calls allowed |
| 🔴 **Outside** | Cached data served, API calls skipped |

---

## 💾 Persistence

All stores use **Redis primary → filesystem JSON fallback**.

| Redis Key | What It Stores |
|:----------|:--------------|
| `nse:watchlist` | 📊 User's tracked stocks |
| `nse:alerts` | 🔔 All fired alerts (deduped by symbol + type + date) |
| `nse:scanResults` | 📋 Latest scan results |
| `nse:activity` | 📝 Audit trail (ring buffer, max 200 events) |
| `nse:security` | 🔐 Lockdown state + session epoch |

> [!IMPORTANT]
> On Vercel, the filesystem is **read-only** — Redis is required in production.

---

## 🚀 Deployment

The app deploys to **Vercel** on push to `main`:

1. Set environment variables in the Vercel dashboard
2. Ensure `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` are configured
3. Push to `main` — Vercel auto-builds and deploys

Each API route runs as a separate serverless function. Cold starts create fresh `NseIndia` instances; warm invocations reuse existing ones.

---

## 🧪 Testing

| | Detail |
|:--|:-------|
| **Framework** | Vitest (node environment, `@` alias resolved, `server-only` stubbed) |
| **Mock Redis** | `vi.mock("./redis", () => ({ getRedis: () => null }))` |
| **Test files** | `src/lib/__tests__/*.test.ts` or co-located `*.test.ts` |
| **Required?** | Encouraged but not required for PRs |
