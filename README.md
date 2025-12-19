# Bitcoin Stamp Chainhook Server

Node/Express service that registers Chainhooks for a Bitcoin Stamp NFT contract (Stacks) and exposes REST endpoints for stats, recent activity, and raw transaction lookups. Supports Hiro-hosted Chainhooks or a local Chainhook node and secures incoming webhooks with a shared token.

## Features
- Auto-registers predicates for mint (paid/free/owner), transfer, and burn calls on the configured contract.
- Accepts Chainhook webhooks, validates auth, and keeps in-memory stats plus recent activity.
- REST API for health, stats, paginated mints/transfers, recent activity feed, user summary, and tx lookup via Hiro Stacks API.
- Works with Hiro Chainhooks API (`CHAINHOOK_PROVIDER=hiro`) or a locally running Chainhook node (`CHAINHOOK_PROVIDER=local`).
- Cloudflared tunnel script to expose local dev servers.

## Requirements
- Node.js 18+
- npm
- Optional: `cloudflared` binary on PATH (for `npm run tunnel`)

## Setup
1) Install dependencies:
```bash
npm install
```

2) Create your env file:
```bash
cp .env.example .env
```
Then edit `.env` with your contract info, network, and webhook token.

### Key environment variables
- `PORT` – HTTP port (default `3000`).
- `CONTRACT_ADDRESS` / `CONTRACT_NAME` – Target contract to watch.
- `STACKS_NETWORK` – `testnet` or `mainnet`.
- `CHAINHOOK_PROVIDER` – `hiro` (hosted) or `local`.
- `HIRO_API_KEY` – Required when using `CHAINHOOK_PROVIDER=hiro`.
- `CHAINHOOK_NODE_URL` – Local Chainhook node URL when `CHAINHOOK_PROVIDER=local`.
- `EXTERNAL_URL` – Public URL where Hiro/local Chainhook can reach your webhook (use cloudflared/ngrok during dev).
- `CHAINHOOK_AUTH_TOKEN` – Shared secret for webhook auth (header `Authorization: Bearer <token>` or `?token=` fallback for Hiro).
- Optional: `CHAINHOOKS_BASE_URL`, `STACKS_API_BASE_URL` to override defaults.

## Running
- Dev (ts-node-dev, auto-reload): `npm run dev`
- Build: `npm run build`
- Prod (after build): `npm start`
- Expose local server via cloudflared: `npm run tunnel` (sets up a `https://...trycloudflare.com` URL—copy into `EXTERNAL_URL`)

On startup the server will register/update predicates/chainhooks for the configured contract and network.

## Choosing a Chainhook provider
- `CHAINHOOK_PROVIDER=hiro` (recommended): Registers via Hiro Chainhooks API. Requires `HIRO_API_KEY` and a publicly reachable `EXTERNAL_URL`.
- `CHAINHOOK_PROVIDER=local`: Registers predicates against your own Chainhook node at `CHAINHOOK_NODE_URL` (localhost URLs are fine).

## REST API
- `GET /health` – Basic heartbeat.
- `GET /api/stats` – Totals (mints, transfers, burns, active users).
- `GET /api/mints?limit=50&offset=0`
- `GET /api/transfers?limit=50&offset=0`
- `GET /api/activity/recent?limit=20` – Mixed feed of recent mints/transfers/burns.
- `GET /api/user/:address` – Activity summary for an address.
- `GET /api/stacks/tx/:txid` – Proxy to Hiro Stacks API (network-aware).

All data is stored in memory; restart clears history.

## Webhook endpoints
- `POST /webhooks/paid-mint`
- `POST /webhooks/free-mint`
- `POST /webhooks/owner-mint`
- `POST /webhooks/transfer` (alias: `/webhooks/transfers`)
- `POST /webhooks/burn`

Auth: send `Authorization: Bearer <CHAINHOOK_AUTH_TOKEN>`. For Hiro-hosted chainhooks (no custom headers), the token can be passed as `?token=<CHAINHOOK_AUTH_TOKEN>` and is appended automatically when `CHAINHOOK_PROVIDER=hiro`.

## Scripts
- `npm run dev` – Start dev server with reload.
- `npm run build` – TypeScript build to `dist/`.
- `npm start` – Run built server.
- `npm run tunnel` – Start a cloudflared tunnel to `http://localhost:3000`.
- `npm run lint` – ESLint.
- `npm test` – Jest (no tests provided yet).

## Notes
- `server.ts` only re-exports `src/index.ts`; use `npm run dev`/`npm run build`.
- Logs warn if required env vars are missing. Check startup output to verify registration succeeded.
- When using Hiro, ensure `EXTERNAL_URL` is not localhost so webhooks can be delivered.
