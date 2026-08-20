# AGENTS.md

## Cursor Cloud specific instructions

This repo is **Bark-Worker**: a single [Cloudflare Workers](https://developers.cloudflare.com/workers/) service that implements the Bark push-notification server API. There is no monorepo, no `Makefile`, and no `docker-compose`. Tooling is [Wrangler](https://developers.cloudflare.com/workers/wrangler/) (the only dependency). `main.js` is the default entry (Cloudflare **D1** / SQLite storage); `main_kv.js` is an alternative KV variant that is not wired into `wrangler.json`.

The npm scripts are the source of truth for commands (see `package.json`): `npm run dev` (= `wrangler dev`), `npm run db:migrate` (local D1 migrations), `npm run db:migrate:remote`, `npm run deploy`, `npm run cf-typegen`.

Non-obvious notes for running locally:

- The update script only runs `npm install`. Before the app works you must apply the local D1 migrations once per fresh workspace: `npm run db:migrate` (applies `migrations/*.sql` to the local simulated D1 under `.wrangler/`). Without this, DB-backed endpoints (`/register`, `/info`, `/push`) fail because the `authorization`/`devices` tables don't exist. `.wrangler/` is gitignored, so re-run migrations after cleaning it.
- Run the dev server fully local/offline — no Cloudflare login is needed: `npx wrangler dev --port 8787 --ip 127.0.0.1`. It serves on `http://127.0.0.1:8787` and auto-provisions a local D1. Wrangler is interactive by default; for scripted D1 commands it falls back to "yes" in non-interactive contexts, or pass flags. `npm run deploy` and `db:migrate:remote` DO require a Cloudflare account + API token with D1 permission and the real `database_id` in `wrangler.json` — not needed for local dev/testing.
- Quick smoke test (no Apple credentials needed): `GET /healthz` → `ok`; `GET /ping` → pong JSON; `GET /register?devicetoken=<token>&key=` returns a new `device_key` and writes a row to D1; `GET /info` reports the current `devices` count. Verify persistence with `npx wrangler d1 execute database --local --command "SELECT * FROM devices;"`.
- `/push` actually forwards to Apple's APNs, so it will not fully succeed without a real registered device token — use `/register` + `/info` as the end-to-end DB-backed check instead. `test.sh` is a manual curl smoke script that requires you to fill in `SERVER_ADDRESS`/`DEVICE_KEY` at the top before running; it is not an automated test suite.
- There is no lint tooling and no automated unit-test framework configured in this repo. "Build" is implicit — Wrangler bundles on the fly at `dev`/`deploy` time.
