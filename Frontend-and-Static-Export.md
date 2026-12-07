# Frontend and Static Export

## Directory Layout (`frontend/`)

| Directory | Responsibility |
|---|---|
| `frontend/app/` | Next.js App Router pages grouped by `(app)`, `(auth)`, `(legal)`, `(public)` |
| `frontend/components/` | Feature UI components (`wallet/`, `trade/`, `bucket/`, `ecosystem/`, `settings/`, `ui/`) |
| `frontend/services/` | IC agent and canister actor layer (`icp.ts`, `wallet/`, `trade/`, `ecosystem.ts`, `profile/`) |
| `frontend/hooks/` | SWR data hooks (`wallet/`, `trade/`, `market/`, `ui/`) |
| `frontend/lib/` | Pure utilities, formatting, token registries, and validation |
| `frontend/language/` | 10-locale translation files (`en`, `hi`, `zh`, `ja`, `ko`, `es`, `fr`, `de`, `pt`, `ru`) and `check.mjs` |
| `frontend/public/` | Static assets, `.ic-assets.json5`, `.well-known/ii-alternative-origins`, MDX docs |
| `frontend/scripts/` | Build and staging helpers |
| `frontend/test/` | Frontend unit tests |

---

## Static Export Constraints

Both Vercel (`icpay.app`) and the IC asset canister (`icpay.cloud`) serve the same Next.js static export (`output: "export"`):

- **No Runtime Node.js Server:** No Server Actions, no runtime `app/api/` routes in static builds, and no request-time `cookies()` or `headers()`.
- **Query-Param Routing:** Detail views use query parameters (`useSearchParams()` inside `<Suspense>`), such as `/ecosystem?id=...` and `/transactions?id=...`, rather than unbounded dynamic `[slug]` routes.
- **No `experimental.inlineCss`:** `inlineCss` stays disabled in `frontend/next.config.ts` so shared CSS is cached via `/_next/static/css/*.css` instead of duplicating stylesheets into every static HTML/RSC payload.
- **Hydration-Safe Caching:** `localStorage` SWR `fallbackData` is gated behind `useSyncExternalStore` (`useHydrated()`) so SSR/static HTML and the initial client hydration pass match.
- **CSP and Origin Parity:**
  - `frontend/public/.well-known/ii-alternative-origins` and `ALTERNATIVE_ORIGINS` in `frontend/services/icp.ts` must remain identical.
  - Security headers (`Content-Security-Policy`, `connect-src`, etc.) must stay aligned between `frontend/vercel.json` and `frontend/public/.ic-assets.json5`.

---

## UI and Component Standards

- UI primitives are imported from `@/components/ui/*` (shadcn).
- Styling uses semantic tokens from `frontend/app/globals.css` (`bg-background`, `text-foreground`, `bg-card`, `border-border`, `bg-primary`, etc.) rather than hardcoded hex or palette classes.
- Icons use `@thesvg/ui-react` via `@/components/ui/icon`.
- UI component files contain zero comments.
