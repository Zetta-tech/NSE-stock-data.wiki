# Code Standards

## General

- Use **npm** for package management
- No comments or docstrings in production code
- No markdown files to explain changes unless explicitly asked
- Use `npm run typecheck` to check for errors, not `npm run build`

---

## Client vs Server Components

- Place `"use client"` as **low as possible** in the component tree (leaf components only)
- When interactivity is needed, create a **new small client component** instead of converting an entire component
- Always add `"use client"` explicitly to **all** client components, even if the parent is already a client component
- You **can** pass server components as children/props to client components — they remain server components. Client/server is determined by **imports**, not nesting
- Do **not** use React state or hooks (`useState`, `useReducer`, `useContext`, `useEffect`, etc.) in server components
- Do **not** use `"use server"` at the top of regular server components — everything is server by default. Use `"use server"` **only** for Server Actions
- Use the `server-only` package for server utilities so they cannot be imported into client components

---

## Security & Secrets

- Only pass minimal, non-sensitive data from server to client components
- Never hardcode secrets anywhere in the frontend
- Do **not** put sensitive values in `NEXT_PUBLIC_*` env variables
- Use `server-only` for modules that must never be bundled client-side

---

## Browser APIs

Guard all browser-only APIs:

- Check `typeof window !== "undefined"` before using `window`, `document`, etc.
- Use `useEffect` for browser-only code in client components
- Use dynamic imports with `ssr: false` if a library requires the browser at import time

---

## Rendering & Hydration

- Ensure server-rendered HTML matches client output (avoid `Date.now()`, `Math.random()` without guards)
- Use `loading.tsx` for route-level loading
- Use `<Suspense>` for async child components — wrap only slow parts, not entire pages
- Place `<Suspense>` **above** the async component, not inside it

---

## Static vs Dynamic Rendering

- Prefer **static rendering** by default
- Be aware of what makes a component dynamic: `searchParams`, `cookies()`, `headers()`, auth checks
- Push auth checks to middleware where possible
- Use `useSearchParams()` in client components for simple query string reads

---

## Data Fetching

**GET requests:**
- Call directly in server components with `fetch`
- Use for reading data (no side effects)

**Mutations (POST/PUT/PATCH/DELETE):**
- Prefer **Server Actions** for UI-specific mutations
- Use route handlers for public APIs or integration surfaces (webhooks, external services)

**Server Actions** (`"use server"`):
- Use for mutations + UI-specific logic, not GET reads
- Always validate inputs with Zod
- Always check authentication/authorization
- Call from server components directly, or from client components via `useTransition` / form submissions

---

## Caching & Revalidation

- Rely on Next.js built-in fetch caching for GET requests in server components
- After mutations, invalidate cache with `revalidatePath()` or `revalidateTag()`
- Avoid waterfall fetches — use `Promise.all()` for independent requests
