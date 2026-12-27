# Echo — Local Autonomous Media Assistant

A self-hosted media automation system, per its `replit.md`: issue natural-language commands ("download everything The Rolling Stones ever did") and Echo parses the intent with a local LLM, dispatches tool calls to qBittorrent, Prowlarr, Lidarr, Radarr, and Sonarr, and streams job progress back. Built as a Replit pnpm workspace (Express 5 API, React + Vite UI, PostgreSQL + Drizzle).

## What's inside

- `artifacts/api-server/src/routes/` — Express routes: `commands`, `jobs`, `downloads`, `search`, `settings`, `stats`, `health`
- `artifacts/api-server/src/lib/` — service clients: `qbittorrent.ts` (WebAPI v2), `prowlarr.ts`, `ollama.ts` (local LLM intent parsing with a rule-based fallback), `arr-services.ts` (Lidarr/Radarr/Sonarr), and `orchestrator.ts` (async job pipeline: parse intent → dispatch → log to DB)
- `artifacts/echo-ui/src/` — React front end (Dashboard, Console, Downloads, Search, Jobs, Settings pages)
- `lib/db/src/schema/` — Drizzle schema: `jobs`, `jobLogs`, `settings` (service URLs/credentials live in a single-row settings table)

## Run

- `pnpm --filter @workspace/api-server run dev` — API (port 8080)
- `pnpm --filter @workspace/echo-ui run dev` — web UI
- Requires `DATABASE_URL` (Postgres) and `SESSION_SECRET`; the media services (qBittorrent, Prowlarr, *arr suite, Ollama) are configured through the Settings UI

## Status

In progress — architecture and integrations are documented in `replit.md`; not verified against live services.
