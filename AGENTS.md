# AGENTS.md

Working notes for AI agents. The authoritative, detailed handoff lives in `CLAUDE.md`;
`README.md` and `docs/` cover architecture, database, security and deployment. This file only
adds cloud-agent-specific setup/run caveats.

## Cursor Cloud specific instructions

### What this is
GatePass is a **frontend-only** app: React 18 + TypeScript + Vite + Tailwind, talking to a
hosted Supabase project (Auth, Postgres, Realtime, RLS). There is no local backend to run —
the "backend" is the shared Supabase project `oxzzeonftrmohdrancex` (see `.mcp.json`). No
Docker, no local database, no migrations to run for development.

### Required secrets (app will not function without them)
The app reads two Vite env vars, and the Supabase client throws immediately if either is
missing:
- `VITE_SUPABASE_URL` — `https://oxzzeonftrmohdrancex.supabase.co`
- `VITE_SUPABASE_ANON_KEY` — the project's public anon key (a JWT). This is the one value that
  is **not derivable** and is not stored in the repo; it must be provided as a secret.

Vite exposes any `VITE_`-prefixed variable already present in the process environment on
`import.meta.env`, so injected Cloud secrets are picked up automatically — no `.env` file is
needed. A local `.env` (git-ignored) also works for manual runs. When the anon key is absent
or a placeholder, `createClient` throws `supabaseUrl is required` / the backend returns
`401 Invalid API key`, and 5 test files that import `src/supabaseClient.ts`
(`hodNav`, `navLinksResolve`, `notifications`, plus 2 others) fail purely for that reason —
the other 940+ tests still pass.

### Commands (see README "Commands" and CLAUDE.md for full detail)
- `npm run dev` — dev server on http://localhost:5174 (Vite).
- `npm run check` — **THE gate**: `tsc -p tsconfig.app.json --noEmit && vitest run`.
- `npm run build` — typecheck + `vite build`.
- `npm run lint` is a **no-op** (bare `tsc --noEmit` type-checks zero files). Use `npm run check`.

### Testing the live flows
Login is required for every screen. Demo accounts on the shared live project use password
`demo123` (per CLAUDE.md), e.g. `hod.it@demo.vms` (HOD), `guard@demo.vms` (security),
`admin@demo.vms` (admin), `staff@demo.vms` (no-access path). These only work once a valid
`VITE_SUPABASE_ANON_KEY` is set. The camera QR scan path cannot be tested over plain HTTP
(needs a secure context — see `docs/DEPLOYMENT.md`).
