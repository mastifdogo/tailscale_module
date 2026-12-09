---
name: tailscale-notes
description: Notes on this repository's Ledger module, Tailscale (id tailscale): Ledger's connection to the tailnet, sharing Ledger at https://<server>.<tailnet>.ts.net with Tailscale Serve through the server's own tailscaled, and warning on the dashboard if the share goes away. Use together with claudeskills:ledger-module for any change to this repository's module code, manifest, migrations, UI or releases.
---

# Tailscale module: what is specific to it

Use the general `claudeskills:ledger-module` skill for Ledger-module work in
general (pushing, the module API, rules, checks, releases); this file adds
only what is specific to this module.

## What it is (`id: tailscale`, schema `mod_tailscale`)

Ledger's connection to the tailnet: shares Ledger with Tailscale Serve through
the server's own tailscaled LocalAPI socket, and warns on the dashboard if the
share goes away. Since 0.6.0 it does **not** use the Tailscale API (no
devices, users, alerts about them, search or billing): the user asked for a
connection only, so don't add API features back without asking.

## Layout and routes

- `server.mjs` (routes, LocalAPI client, Serve setup, the share check),
  `lib.mjs` (address detection, Serve config building, probes: no Ledger or
  tailscaled needed) and `ui/index.html` (one page, built with an `h()`
  helper; API data only ever goes in as text).
- Routes, all under `/api/v1/m/tailscale` (listed in the README):
  `GET /node`, `POST /node/serve`, `DELETE /node/serve`,
  `PUT /node/settings` (`{serve_target?, serve_port?, socket_path?, serve_http?}`),
  `POST /node/login` (returns `{auth_url}`).
- No manifest settings fields: the Serve options (address, HTTPS port, socket,
  plain http) and `serve_wanted` live in `mod_tailscale.settings` of the main
  books and are changed under Settings → Tailscale (the manifest's
  `settings.page`, `ui/settings.html`, which opens `ui/index.html#settings`).

## Roles and organizations

The Serve options describe the machine, so they're read and written in the
main books (`inMain`) and changed only by admins of the main books
(`requireServeAdmin`). `GET /node` reports `can_manage` and gives the
machine's details (socket, service user, addresses, tailnet, IPs, Serve
entries) only to them; everyone else gets `publicNodeInfo` (connected,
serving). The share warning goes to every organization (`eachOrg`).

## Testing

- `npm test` (`node --test`, no dependencies, no database) covers `lib.mjs`.
- Ledger's checker: `sh scripts/check.sh` (with `TEST_DATABASE_URL` for the
  live part, `--serve 8098` to keep it running).
- The routes talk to `tailscaled` on the Ledger server; the checker can't
  exercise them without one, so test Serve changes against a real tailscaled
  or the stand-ins in `test/` (`withLedger`, `describeServe`).

## What not to break

- Changing what it shares changes how Ledger is reached: confirm with the
  user before touching Serve defaults.
- The module itself installs and runs nothing: Ledger's service is sandboxed
  (no root, read-only system), so it only talks to the existing tailscaled
  socket.
- 0.6.0 cleanup (`forgetApiFeatures`, once per organization): clears the old
  API settings from Ledger's settings store and the old dashboard items;
  migration 006 dropped the device, user and sync tables and old settings
  columns. The `charges` table (pre-0.6.0 billing) is kept as history; its
  journal entries stay in the books with their `charge:<id>` links. Don't
  drop it.
