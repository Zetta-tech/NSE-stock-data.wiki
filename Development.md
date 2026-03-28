# Development

Commands, environment, deployment, and testing.

---

## Commands

```bash
npm run dev          # Dev server (port 3000, requires .env)
npm run typecheck    # tsc --noEmit — must pass before any PR
npm run lint         # ESLint
npm test             # Vitest suite (single run)
npm run test:watch   # Vitest watch mode
```

> [!CAUTION]
> Do **not** run `npm run build` to check for errors — it breaks the local dev server. Use `npm run typecheck` instead.

---

## Environment Variables

| Variable | Required | Description |
|:---------|:--------:|:------------|
| `AUTH_USERNAME` | Yes | Login username |
| `AUTH_PASSWORD` | Yes | Login password |
| `ADMIN_USERNAME` | Yes | Admin username (can bypass lockdown) |
| `ADMIN_PASSWORD` | Yes | Admin password |
| `AUTH_SECRET` | Yes | Session signing key — `openssl rand -hex 32` |
| `UPSTASH_REDIS_REST_URL` | No | Upstash Redis URL (falls back to filesystem) |
| `UPSTASH_REDIS_REST_TOKEN` | No | Upstash Redis token |
| `GITHUB_TOKEN` | No | For AI alert builder (GitHub Issue creation) |
| `GITHUB_REPO` | No | Target repo for alert issues |

> [!TIP]
> Copy `.env.example` → `.env` and fill in credentials. Redis is optional locally — the app falls back to filesystem JSON.

---

## Market Hours (IST)

| Window | Behavior |
|:-------|:---------|
| **09:15 – 15:30** | Live trading — real-time API calls |
| **09:00 – 16:00** | Extended — API calls allowed |
| **Outside** | Cached data served, API calls skipped |

---

## Deployment

The app deploys to **Vercel** on push to `main`:

1. Set environment variables in the Vercel dashboard
2. Ensure `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` are configured
3. Push to `main` — Vercel auto-builds and deploys

Each API route runs as a separate serverless function. Cold starts create fresh `NseIndia` instances; warm invocations reuse existing ones.

---

## Testing

| | Detail |
|:--|:-------|
| **Framework** | Vitest (node environment, `@` alias resolved, `server-only` stubbed) |
| **Mock Redis** | `vi.mock("./redis", () => ({ getRedis: () => null }))` |
| **Test files** | `src/lib/__tests__/*.test.ts` or co-located `*.test.ts` |
| **Required?** | Encouraged but not required for PRs |

---

## Persistence

All stores use **Redis primary → filesystem JSON fallback**. See [[Architecture#persistence-layer|Architecture → Persistence Layer]] for the full Redis key reference.

> [!IMPORTANT]
> On Vercel, the filesystem is **read-only** — Redis is required in production.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|:--------|:------------|:----|
| App starts but no data loads | Missing `.env` or incorrect `AUTH_SECRET` | Copy `.env.example` → `.env` and fill in all required credentials |
| Redis errors on startup | `UPSTASH_REDIS_REST_URL` not set | Non-fatal locally — app falls back to filesystem JSON automatically |
| Alerts not firing during testing | Outside 09:00–16:00 IST window | API calls are suppressed outside market hours by design; use historical data mode |
| `npm run build` fails | TypeScript errors | Run `npm run typecheck` first and resolve all reported errors |
| Stale data after a code change | Next.js route cache not cleared | Run `revalidatePath()` or restart the dev server |
