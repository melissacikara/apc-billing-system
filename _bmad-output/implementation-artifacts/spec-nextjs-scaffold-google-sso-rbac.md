---
title: 'Next.js Scaffold + Google SSO + RBAC Middleware'
type: 'feature'
created: '2026-04-02'
status: 'in-review'
baseline_commit: 'NO_VCS'
context: ['_bmad-output/planning-artifacts/prd.md']
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** APC Billing & Operations System has no codebase yet. There is no application to build features into, no authentication layer, and no way to enforce the three-role access model (Coach, Operations Support, Owner/Approver) described in the PRD.

**Approach:** Bootstrap a Next.js 14 App Router project with TypeScript, configure NextAuth.js with the Google OAuth provider using APC's Google Workspace, implement a role-based middleware layer that gates routes by role, and produce a minimal authenticated shell — a working app you can sign into and see role-appropriate landing screens.

## Boundaries & Constraints

**Always:**
- Next.js 14 App Router (not Pages Router)
- TypeScript strict mode
- NextAuth.js v5 (Auth.js) for Google OAuth — server-side sessions, never expose tokens to the client
- Three roles exactly as PRD defines: `coach`, `operations_support`, `owner_approver`
- Role enforcement in middleware (server-side); client-side role checks are UI convenience only
- Google SSO is the sole auth mechanism — no username/password fallback
- Session expires after 8 hours of inactivity (NextAuth session maxAge)
- All environment secrets in `.env.local`, never committed

**Ask First:**
- If a role assignment strategy other than a hardcoded seed map is needed before the DB exists (see Design Notes)
- If the Google Cloud OAuth app credentials already exist and the redirect URI needs a specific domain

**Never:**
- Pages Router
- Credentials provider or any non-Google auth
- Redux or heavy state management — React Context is sufficient at this stage
- Any database integration in this spec — that is deferred
- Any feature UI beyond a role-gated landing screen per role

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Unauthenticated access | User visits any protected route | Redirect to `/login` page with Google Sign-In button | — |
| Successful Google SSO | Valid APC Google Workspace account in allowed-emails seed | Redirect to role-appropriate landing screen | — |
| Google account not in allowed list | Valid Google account but email not in seed map | `/unauthorized` page explaining access is restricted | Do not expose which emails are allowed |
| Role: coach | Authenticated as coach role | Land on `/coach/dashboard` stub | — |
| Role: operations_support | Authenticated as ops support role | Land on `/admin/dashboard` stub | — |
| Role: owner_approver | Authenticated as owner/approver | Land on `/admin/dashboard` stub (same shell, elevated badge) | — |
| Session expired (8h) | User returns after 8h inactivity | Redirect to `/login`, session cleared | — |
| Direct URL access to wrong role route | Coach tries to access `/admin/*` | 403 page, not a redirect loop | Log attempt server-side |

</frozen-after-approval>

## Code Map

- `package.json` -- project root, dependencies
- `next.config.ts` -- Next.js config
- `tsconfig.json` -- TypeScript strict config
- `middleware.ts` -- root-level Next.js middleware; enforces auth + role on all protected routes
- `auth.ts` -- NextAuth.js config: Google provider, session callbacks, role injection into JWT/session
- `app/layout.tsx` -- root layout with SessionProvider
- `app/login/page.tsx` -- public login page with Google Sign-In button
- `app/unauthorized/page.tsx` -- shown when authenticated but not authorized
- `app/coach/dashboard/page.tsx` -- coach landing stub (role-gated)
- `app/admin/dashboard/page.tsx` -- admin/owner landing stub (role-gated)
- `app/api/auth/[...nextauth]/route.ts` -- NextAuth route handler
- `lib/roles.ts` -- role type definitions, allowed-email seed map, role lookup helper
- `lib/auth-utils.ts` -- server-side session helpers (getServerSession wrappers)
- `.env.local.example` -- documented env var template (committed); `.env.local` gitignored

## Tasks & Acceptance

**Execution:**
- [x] `package.json` -- init Next.js 14 App Router project with TypeScript; add dependencies: `next-auth@beta` (Auth.js v5), `@auth/core` -- foundation for all subsequent tasks
- [x] `tsconfig.json` -- enable strict mode, path aliases (`@/*` → `./`) -- type safety from day one
- [x] `next.config.ts` -- minimal config; ensure no src/ directory assumption if project root is flat -- project structure baseline
- [x] `lib/roles.ts` -- define `Role` union type (`'coach' | 'operations_support' | 'owner_approver'`); export `ROLE_EMAIL_MAP`: `Record<string, Role>` seeded with Melissa's email as `owner_approver`, placeholder entries for Dan and one test coach; export `getRoleByEmail(email: string): Role | null` -- role resolution before DB exists
- [x] `auth.ts` -- configure NextAuth with Google provider; in `jwt` callback inject role from `getRoleByEmail`; in `session` callback expose `role` on `session.user`; set `maxAge: 8 * 60 * 60` -- single source of auth truth
- [x] `app/api/auth/[...nextauth]/route.ts` -- wire NextAuth route handler -- required for OAuth redirects
- [x] `proxy.ts` (renamed from `middleware.ts` per Next.js 16 convention) -- protect all routes under `/coach/*` and `/admin/*`; unauthenticated → redirect `/login`; authenticated but wrong role → redirect `/unauthorized`; public routes: `/login`, `/unauthorized`, `/api/auth/*` -- server-side enforcement
- [x] `app/layout.tsx` -- root layout wrapping children in SessionProvider with minimal global styles -- session available app-wide
- [x] `app/login/page.tsx` -- clean login page: APC logo placeholder, "Sign in with Google" button using `signIn('google')`; no other UI -- single entry point for all users
- [x] `app/unauthorized/page.tsx` -- static page explaining access is restricted; link back to `/login` -- graceful handling of unauthorized access
- [x] `app/coach/dashboard/page.tsx` -- stub: shows "Coach Dashboard" heading and `session.user.email`; role badge -- confirms role gating works for coaches
- [x] `app/admin/dashboard/page.tsx` -- stub: shows "Admin Dashboard" heading and `session.user.email`; role badge distinguishing `operations_support` vs `owner_approver` -- confirms role gating works for admin roles
- [x] `lib/auth-utils.ts` -- export `requireRole(role: Role | Role[])` server component helper that calls `getServerSession` and throws/redirects if role mismatch -- reusable guard for future server components
- [x] `.env.local.example` -- document required vars: `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET`, `AUTH_SECRET`, `NEXTAUTH_URL`; include inline step-by-step instructions for creating a Google Cloud OAuth app (new project → enable Google+ API → OAuth consent screen → create credentials → authorized redirect URIs) -- onboarding clarity and setup guide in one place

**Acceptance Criteria:**
- Given an unauthenticated user, when they visit `/coach/dashboard`, then they are redirected to `/login`
- Given an unauthenticated user, when they visit `/admin/dashboard`, then they are redirected to `/login`
- Given a user whose email is in the seed map as `coach`, when they complete Google SSO, then they land on `/coach/dashboard` and see their email and a "Coach" role badge
- Given a user whose email is in the seed map as `owner_approver`, when they complete Google SSO, then they land on `/admin/dashboard` and see their email and an "Owner/Approver" badge
- Given a user whose email is in the seed map as `coach`, when they navigate directly to `/admin/dashboard`, then they see the `/unauthorized` page (not a redirect loop, not a 500)
- Given a user whose Google account is not in the seed map, when they complete Google SSO, then they see the `/unauthorized` page
- Given an authenticated user, when their session is older than 8 hours, then they are redirected to `/login`
- Given any route under `/api/auth/*`, when accessed without a session, then NextAuth handles it normally (no middleware interference)

## Design Notes

**Role assignment before the DB exists:** The `ROLE_EMAIL_MAP` in `lib/roles.ts` is an intentional temporary strategy — it lets the app be fully functional and testable before the database schema is built. When the user table is added (deferred spec), the role lookup will switch to a DB query and this map becomes a migration seed. This is not a hack; it's a deliberate two-phase approach.

**Auth.js v5 (NextAuth beta):** Auth.js v5 is the current recommended version for Next.js App Router. It uses the new `auth()` helper and edge-compatible middleware. The route handler pattern is `app/api/auth/[...nextauth]/route.ts` with `export { GET, POST }` from the auth config.

## Verification

**Commands:**
- `npm run dev` -- expected: server starts on localhost:3000, no TypeScript errors
- `npm run build` -- expected: clean build, zero type errors, zero lint errors
- `npx tsc --noEmit` -- expected: exits 0

**Manual checks:**
- Visit `http://localhost:3000/coach/dashboard` without signing in → should redirect to `/login`
- Sign in with a Google account seeded as `coach` → should land on `/coach/dashboard` with role badge
- Sign in with a Google account seeded as `owner_approver` → should land on `/admin/dashboard` with role badge
- Manually navigate a coach session to `/admin/dashboard` → should show `/unauthorized`
