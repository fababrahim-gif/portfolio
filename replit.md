# ARENA — Gaming Tournaments

## Overview

ARENA is a mobile-first Arabic gaming tournaments platform (Free Fire, PUBG,
EA Sports FC, Blood Strike, etc.) with a black-and-gold theme. All users
sign in with email + password (registration via `/register`). Admins manage
games, rooms, payment methods, deposits/withdrawals, per-room chat, and can
promote/demote other admins.

## Stack

- **Monorepo**: pnpm workspaces, TypeScript 5.9, Node.js 24
- **Frontend** (`artifacts/arena`): React + Vite, Tailwind v4, shadcn/ui,
  wouter, TanStack Query, Arabic RTL.
- **Backend** (`artifacts/api-server`): Express 5, Pino, sessions via
  `express-session` with a custom SQLite-backed store.
- **Database**: SQLite (Node 24's built-in `node:sqlite` module). DB file is
  stored at `artifacts/api-server/data/arena.db`.
- **Auth**: Session cookies (`arena.sid`). Every account (admin and player)
  has a bcrypt-hashed password. New users register via `POST /api/auth/register`
  (min 6 chars; 409 on duplicate).
- **API codegen**: Orval (OpenAPI spec at `lib/api-spec/openapi.yaml`,
  generated client in `lib/api-client-react`).

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/api-server run dev` — run API server (port 8080)
- `pnpm --filter @workspace/arena run dev` — run web app

## Default Admin Credentials

Configured via env (with defaults if unset):

- `ADMIN_EMAIL` (default `admin@arena.com`)
- `ADMIN_PASSWORD` (default `admin123`)

The admin row is upserted on every server start with the env values.

## Routes

- `/` — landing page with stats and featured games
- `/login` — email + password login
- `/register` — create a new player account
- `/games` — list of games
- `/games/:id` — game detail with available rooms (join button)
- `/rooms/:id` — room detail with player list and live chat (admin or joined players only)
- `/wallet` — guest wallet (deposit / withdraw / history)
- `/admin` — admin dashboard (transactions, games, rooms, chat moderation, payment methods, users)

## Architecture Notes

- The Vite dev server proxies `/api` → `http://localhost:8080` so cookies
  flow on the same origin in dev. In production, path-based artifact routing
  on Replit handles this automatically.
- Withdrawal requests deduct the amount from the user's balance immediately;
  rejecting refunds it. Deposits credit the balance only on approval.
- All transaction status updates run inside SQLite transactions for
  consistency. Room joining also runs in a transaction with a capacity check
  to strictly enforce `maxPlayers`.
- **Per-room chat** (`room_messages`): only admins can post by default; admins
  grant per-user posting permission via `room_post_permissions`. Only joined
  players (or admins) can read messages. Real-time delivery via Server-Sent
  Events at `GET /api/rooms/:id/stream` (events: `message`, `messageDeleted`,
  `playerJoined`, `permissionChanged`, `roomUpdated`).
- **Joining rooms**: requires (1) at least one *approved* deposit transaction
  (returns HTTP 402 with WhatsApp support message otherwise) and (2) a
  game-specific player ID (`gameUserId`, stored on `room_entries`). Entry fee
  is logged as a `room_entry` transaction. Existing rooms were one-shot wiped
  via marker file `.rooms_wiped_v1` on first server start.
- **Room images**: each room has its own optional banner `imageUrl` (data URL
  or http URL) settable via `POST /api/rooms` and `PATCH /api/rooms/:id`.
  Falls back to the parent game's image, then to a trophy icon.
- **Admin management**: any admin can promote/demote other users via
  `/api/admin/users/:id/{promote,demote}`. The primary admin (matching
  `ADMIN_EMAIL`) cannot be demoted, and admins cannot demote themselves.
- **Support**: WhatsApp `+222 33476592` is shown in the layout footer and on
  every room detail page; the join error toast for missing deposits also
  references it.

See the `pnpm-workspace` skill for workspace structure and package details.
