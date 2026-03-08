<div align="center">

# 📐 Code Standards

Client vs server components, security, data fetching, and caching.

</div>

---

## 📌 General

- Use **npm** for package management
- No comments or docstrings in production code
- No markdown files to explain changes unless explicitly asked
- Use `npm run typecheck` to check for errors, **not** `npm run build`

---

## 🖥️ Client vs Server Components

<table>
<tr>
<td width="50%" valign="top">

### ✅ Do

- Place `"use client"` as **low as possible** (leaf components only)
- Create **small client components** for interactivity instead of converting entire components
- Always add `"use client"` explicitly to **all** client components
- Pass server components as children/props to client components — they remain server components

</td>
<td width="50%" valign="top">

### ❌ Don't

- Use React state or hooks in server components
- Use `"use server"` at the top of regular server components — everything is server by default
- Forget: client/server is determined by **imports**, not nesting

</td>
</tr>
</table>

> [!NOTE]
> `"use server"` is **only** for Server Actions, not for marking components as server-rendered.

---

## 🔐 Security & Secrets

- Only pass minimal, non-sensitive data from server → client
- Never hardcode secrets in the frontend
- Do **not** put sensitive values in `NEXT_PUBLIC_*` env variables
- Use `server-only` for modules that must never be bundled client-side

---

## 🌐 Browser APIs

Guard all browser-only APIs:

```ts
// ✅ Check before using
if (typeof window !== "undefined") {
  // safe to use window, document, etc.
}

// ✅ Use useEffect for browser-only code
useEffect(() => {
  // browser-only logic here
}, []);

// ✅ Dynamic import for browser-only libraries
const Component = dynamic(() => import("./BrowserOnly"), { ssr: false });
```

---

## 🔄 Rendering & Hydration

- Ensure server-rendered HTML matches client output
- Avoid `Date.now()`, `Math.random()` without guards
- Use `loading.tsx` for route-level loading
- Use `<Suspense>` for async child components — wrap only slow parts
- Place `<Suspense>` **above** the async component, not inside it

---

## ⚡ Static vs Dynamic Rendering

| Prefer | Avoid |
|:-------|:------|
| Static rendering by default | Unnecessary dynamic rendering |
| Auth checks in middleware | Auth checks that force dynamic |
| `useSearchParams()` in client components | `searchParams` in server components (forces dynamic) |

> [!TIP]
> What makes a component dynamic: `searchParams`, `cookies()`, `headers()`, auth checks.

---

## 📡 Data Fetching

### GET Requests
- Call directly in server components with `fetch`
- Use for reading data (no side effects)

### Mutations (POST/PUT/PATCH/DELETE)
- Prefer **Server Actions** for UI-specific mutations
- Use route handlers for public APIs or webhooks

### Server Actions (`"use server"`)

| ✅ Do | ❌ Don't |
|:------|:---------|
| Use for mutations + UI logic | Use for GET reads |
| Validate inputs with Zod | Skip auth/authorization checks |
| Call via `useTransition` / form submissions | Call without input validation |

---

## 🗄️ Caching & Revalidation

- Rely on Next.js built-in fetch caching for GET requests in server components
- After mutations, invalidate cache with `revalidatePath()` or `revalidateTag()`
- Avoid waterfall fetches — use `Promise.all()` for independent requests
