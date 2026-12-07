# KurdLove

## Shared repository

The shared source repository is [lallod/kurdlove-shared](https://github.com/lallod/kurdlove-shared).
It contains the current working source for the mobile app, admin, Supabase,
shared packages, supporting services, tools, design references and reviewed
verification summaries. It starts with a clean history; the original repositories
and a hash-verified local snapshot remain available for recovery.

The active mobile app stays at `rork-2026-main/expo`. Keep the repository layout,
native modules and existing backend identities. `rork.json` describes the app root;
this does not prove Rork has connected or accepted this monorepo.
Continue the existing Expo project where supported. A native Swift/Kotlin rebuild
requires a separate product decision.

`PLAN.md` remains the only task/status authority. Hand off one existing task ID and
source commit at a time between Codex and Rork. Codex uses `codex/` branches;
Rork's actual synchronization branch must be verified before it writes.

The complete local verification archive, private admin screenshots, environment
secrets, signing credentials and generated build/cache files are not Git content.
The transfer record in `docs/verification/c01-github-shared-2026-12-07/completion.json`
identifies the protected evidence required by the existing plan checks. A fresh
clone needs those original files through the private evidence channel before
`pnpm plan:check` can pass. Missing evidence must not be replaced with placeholder
files or used to erase completed test results.

GitHub Actions are initially disabled for this new repository. Configure the
intended environment, private evidence and authorized build path before enabling
them. This source transfer does not activate production or establish app readiness.

KurdLove is a Kurdish dating and community application with dating, messaging, posts, stories, questions, events, services, safety tools, notifications, memberships, and web administration.

## Active release path

Only these components form the current public-release product:

```text
rork-2026-main/expo/   Expo and React Native app
apps/web/              Web admin dashboard
supabase/              Database, storage policies, functions, and migrations
packages/shared/       Shared contracts used by the active surfaces
```

Production uses Supabase project `eauapgyhgzzasibwfxpp`; preview/staging uses `jajzwkfwuoxkvisvznet`. The local app currently targets staging. App and admin builds must use the explicitly selected environment, not assume that every local configuration is production. Frontend builds must never contain a database password or Supabase service-role key.

## Legacy tracks

These components are retained for reference and are not part of the current release gate:

```text
apps/mobile/           Earlier Expo prototype
apps/api/              Earlier Prisma and Postgres API track
kurdmatch2025/         Older KurdMatch product
our-love-story/        Older local reference project, when present
sharakam-platform/     Older local reference project, when present
```

Do not deploy, seed, or connect these tracks to production unless a separate migration decision explicitly reactivates them. Their checks remain available through `pnpm ci:legacy-check` but do not decide whether the active KurdLove app can be released.

## Run locally

Install the workspace dependencies and the active app's separate npm dependencies, then start the active app:

```powershell
pnpm install
npm --prefix rork-2026-main/expo ci
pnpm dev
```

The Expo web preview opens at `http://localhost:8091`. Start the admin separately:

```powershell
pnpm admin:dev
```

The admin opens at `http://127.0.0.1:3000/admin`.

## Release checks

Run the same source-level gate used by GitHub:

```powershell
pnpm release:ci
```

This verifies the active Expo app, web admin, Supabase contracts, registered routes, the signed-out production boundary, all isolated authenticated browser interactions, build output, production-safe configuration, secrets rules, and release housekeeping. It does not replace physical iPhone/Android tests or provider tests for email, payments, and push delivery.

Checks that use the live Supabase project are intentionally separate because they require private credentials and create disposable data:

```powershell
pnpm supabase:target:auth-smoke
pnpm supabase:target:full-lifecycle-smoke
pnpm supabase:target:admin-edge-smoke
```

Use [PLAN.md](PLAN.md) as the only execution plan and status register. Its scope is locked; status and evidence can be updated without creating another plan. Older reports and operational runbooks are evidence/procedures only. Run `pnpm plan:check` to verify the plan lock and references, not product readiness.

The [September 10 polish scan](docs/kurdlove-final-polish-scan-2026-09-10.md) records local verification, duplicate-file decisions and remaining external gates. Run `node scripts/repository-file-audit.cjs` for an exact-byte duplicate inventory; it never deletes files automatically. Separate platform icons and framework entry points can intentionally have identical contents.
