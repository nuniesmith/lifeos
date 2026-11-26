# AGENTS.md — lifeos

A self-hosted replacement for the household's Notion "Life OS" workspace: SvelteKit 2 / Svelte 5 / TypeScript, PostgreSQL 17, nginx. Two users (Jordan and Kayla), live on **freddy** at `lifeos.7gram.xyz`, tailnet-only, state in `/srv/lifeos`.

## Shared context

Read the shared agent context first: `soul.md` and `memory.md` (especially §2) in the [agents repo](https://github.com/nuniesmith/agents).

## Start here

- **`IMPLEMENTATION_PLAN.md` is the spec** — phased tasks with per-phase gates; its checkboxes record what's done. Start there, not from guesses.
- The compose services live in the **freddy** repo (since 2026-10-09); a merge there redeploys. This repo's CI builds and publishes the `:main` image that freddy pulls.

## Traps (each paid for once)

- **Never pass a JS `Date` as a SQL param** — the drizzle-wrapped client breaks it. Send ISO strings.
- `updated_at` triggers exist only on migration-0004 tables. Don't assume them elsewhere.
- Authorization lives in SQL (`readableScope`). Someone else's private row is a **404, never a 403**.
- `npm run build` is the only check that catches server code leaking into the browser bundle. Run it.
- E2E: "today" must come from the household clock (America/Toronto), and test titles must be unique — all e2e users share one household.
- The import CLI isn't in the prod image; production imports run in a one-off container on freddy. The Notion importer is idempotent by `notion_page_id` — and a re-import **overwrites in-app edits**, so never re-import casually.
- New npm advisories turn every CI run red until the lockfile is fixed (`npm audit fix --package-lock-only`). It has happened 4 times; fix promptly — blocked CI means no deploys.

## Rules

- **Privacy is absolute:** the household's health and financial data never goes into commits, PRs, fixtures, tests or logs. Test data is invented, always.
- A PR is "ready" only when its own CI is green on its own head (check, unit, integration, e2e, bootstrap, audit, image build). Since #50, main pushes only build, scan and deploy — the PR run is the only safety net.
- After a deploy, verify on freddy: image sha, migrations applied, the app actually answering — not the workflow checkmark.
