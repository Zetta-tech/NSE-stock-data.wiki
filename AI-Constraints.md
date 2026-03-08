<div align="center">

# 🤖 AI Agent Constraints

Rules and patterns for AI agents working on this codebase.

</div>

---

## 📂 File Layout

| Directory | Purpose |
|:----------|:--------|
| `src/app/` | Next.js App Router pages and API route handlers |
| `src/components/` | React client components (`"use client"` directive) |
| `src/lib/` | Server-side utilities (`import "server-only"` at top) |
| `docs/` | Documentation (read-only for agents) |

---

## ✍️ Code Style

| Rule | |
|:-----|:--|
| No comments or docstrings | in production code |
| No JSDoc annotations | |
| Use Zod | for all API input validation |
| All `src/lib/` files | must start with `import "server-only"` |
| `"use client"` | goes at leaf component level only |
| Import aliases | `@/lib/...` and `@/components/...` |
| Prefer | `const` over `let`, arrow functions, destructuring |
| No `any` types | |

---

## 🚫 Restrictions

> [!CAUTION]
> These are hard rules — do **not** break them.

- ❌ Do **not** add new NPM dependencies
- ❌ Do **not** modify config files (`next.config`, `tailwind.config`, `tsconfig`, `postcss.config`)
- ❌ Do **not** modify auth infrastructure (`middleware.ts`, `lockdown.ts`, `redis.ts`, auth route)
- ❌ Do **not** make unrelated refactors or "improvements"
- ❌ Do **not** add error boundaries or React Suspense wrappers

---

## 💾 Persistence Pattern

Follow the existing Redis + filesystem fallback pattern from `src/lib/activity.ts`:

```ts
import "server-only";
import { getRedis } from "./redis";

const REDIS_KEY = "nse:your-key";

let memData: YourType[] | null = null;

async function load(): Promise<YourType[]> {
  const r = getRedis();
  if (r) return (await r.get<YourType[]>(REDIS_KEY)) ?? [];
  // filesystem fallback...
}

async function save(data: YourType[]): Promise<void> {
  const r = getRedis();
  if (r) { await r.set(REDIS_KEY, data); return; }
  // filesystem fallback...
}
```

---

## 🧪 Testing

| | Detail |
|:--|:-------|
| **Framework** | Vitest |
| **Mock Redis** | `vi.mock("./redis", () => ({ getRedis: () => null }))` |
| **Test files** | `src/lib/__tests__/` or co-located `*.test.ts` |
| **Required?** | Encouraged but not required |
| **Run** | `npm run typecheck` (must pass), `npm test` (if tests exist) |

---

## 🛣️ API Route Pattern

```ts
import { NextResponse } from "next/server";

export const dynamic = "force-dynamic";

export async function GET() {
  try {
    const data = await loadData();
    return NextResponse.json(data);
  } catch {
    return NextResponse.json({ error: "Failed" }, { status: 500 });
  }
}
```
