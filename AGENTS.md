# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this project is

A small, private, self-hosted gateway for MCP (Model Context Protocol) servers, run with Docker Compose.

- Each **stdio-based MCP server** is wrapped by [supergateway](https://github.com/supercorp-ai/supergateway) so it is reachable over **Streamable HTTP**.
- **nginx** is the single public entry point (port `48080`). It routes by path (`/<name>`) to the matching wrapper and enforces **token auth via the `X-MCP-PROXY-PASS` header, with a separate token per wrapped server** (the deployment environment strips `Authorization` headers, so HTTP Basic auth cannot be used).
- Currently wrapped: the Mealie MCP server (`https://github.com/rldiao/mealie-mcp-server`) at `/mealie`, the AnyList MCP server (`https://github.com/bobby060/anylist-mcp`) at `/anylist`, the Gitea MCP server (`https://gitea.com/gitea/gitea-mcp`) at `/gitea`, the Actual Budget MCP server (`https://github.com/s-stefanov/actual-mcp`) at `/actual`, and the Grist MCP server (`https://github.com/nic01asFr/mcp-server-grist`) at `/grist`.

This is for one person's private use. Prefer simple, auditable solutions over feature-rich ones. Do not introduce a heavy gateway or orchestration layer unless asked.

## Layout

```
docker-compose.yml           # one supergateway service per wrapped server, plus nginx
.env.example                 # template for .env (secrets); .env itself is never committed
add-auth.sh                  # creates/rotates auth/<name>.tokens and prints the X-MCP-PROXY-PASS header once
Dockerfile.<name>            # one image per wrapped server:
                             # mealie: python:3.12-slim, NATIVE streamable-HTTP (no supergateway), pinned mealie-mcp-server commit + mcp SDK
                             # anylist: node + git + build tools, clones and npm ci's the wrapped server
                             # gitea: multi-stage (golang:1.27-alpine builds gitea-mcp, node:22-slim runtime + supergateway)
                             # actual: node + build tools, npm i -g actual-mcp pinned, runs as node user
                             # grist: python:3.12-slim, NATIVE streamable-HTTP (no supergateway), pinned mcp-server-grist + fastmcp
nginx/nginx.conf             # main nginx config; includes nginx/locations/*.conf
nginx/locations/<name>.conf  # one location block per wrapped server
auth/                        # generated token files (gitignored, mounted read-only into nginx)
```

## How requests flow

```
client --(X-MCP-PROXY-PASS: <token>)--> nginx:48080/<name> --> <name>-mcp:8000/mcp (supergateway) --stdio--> MCP server process
```

`grist-mcp` and `mealie-mcp` are the exceptions: they serve streamable HTTP natively (no supergateway, no stdio) — see the grist and mealie notes below.

- nginx checks the `X-MCP-PROXY-PASS` token against `auth/<name>.tokens` (via the `map` blocks in `nginx/nginx.conf`), then strips that header — and any `Authorization` header — before proxying; wrapped servers never see the gateway credential.
- Wrapper containers publish **no ports**. Only nginx is reachable from outside the Docker network.
- nginx resolves upstreams per request (`resolver 127.0.0.11` plus a `set $upstream` variable), so it still starts if a wrapper is down.

## Common commands

```bash
docker compose up -d --build        # start / rebuild
docker compose logs -f mealie-mcp   # wrapper logs (first place to look when something fails)
docker compose logs -f nginx
docker compose exec nginx nginx -t  # validate nginx config
docker compose restart nginx        # pick up new/changed location files and token files
                                    # (locations/ and auth/ are directory mounts, so they update live)
# After editing nginx/nginx.conf itself, RESTART IS NOT ENOUGH: it is a single-file
# bind mount and editing replaces the inode, so the old container keeps the old file.
# Recreate instead: docker compose up -d --force-recreate nginx
bash add-auth.sh <name> [--add]     # create or rotate a token (prints the header once)
```

Smoke test (replace the token):

```bash
curl -H "X-MCP-PROXY-PASS: <token>" -X POST http://localhost:48080/<name> \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}'
```

Expected: no token gives `401`; an unknown path gives `404`; a valid token gives an MCP `initialize` result. Responses may be SSE-formatted (`data: {...}` lines). That is normal for Streamable HTTP.

## Adding a wrapped server

Follow this checklist exactly so the conventions stay consistent:

1. **Dockerfile:** add `Dockerfile.<name>` — `node:22-slim` + git + `npm install -g supergateway`, then install/build the wrapped server (anylist-mcp is plain JS: clone with `--recurse-submodules`, `npm ci --omit=dev`, no build step). For servers with a native streamable-HTTP mode, consider skipping supergateway entirely — see the `mealie-mcp` and `grist-mcp` notes above (`python:3.12-slim`, pinned at build, env- or flag-configured, `ENTRYPOINT` the server itself).
2. **Compose:** add a service named `<name>-mcp` with `build: { context: ., dockerfile: Dockerfile.<name> }`. Set `--stdio "<command>"`, `--outputTransport streamableHttp`, `--port 8000`, `--streamableHttpPath /mcp`, plus the `--stateful` flags used by the existing services. Pass its secrets via `environment:` from `.env` using `${VAR:?message}`. Do **not** publish ports. For anylist-mcp the stdio command is `node src/server.js` (from the app dir) and the secrets are `ANYLIST_USERNAME` / `ANYLIST_PASSWORD` / `ANYLIST_LIST_NAME` (the last is the default list for calls that omit `list_name`; the server errors on such calls when it is unset or names a list that doesn't exist).
3. **nginx:** copy `nginx/locations/mealie.conf` to `nginx/locations/<name>.conf`; change the location path, the token-map variable (`$<name>_token_ok`), and the upstream host name. Use an exact-match `location = /<name>`. Also add a `map $http_x_mcp_proxy_pass $<name>_token_ok { default 0; include /etc/nginx/auth/<name>.tokens; }` block to `nginx/nginx.conf`.
4. **Auth:** run `bash add-auth.sh <name>` and give the printed `X-MCP-PROXY-PASS` header to the user. Never invent, log, or commit credentials. Reload nginx so the new token file is read: `docker compose exec nginx nginx -s reload`.
5. **Env:** add any new variables to `.env.example` (placeholders only).
6. Reload nginx, run the smoke test, and confirm 401 without a token and that one server's token does **not** work on another server's path.

Note: the `anylist-mcp` service was aligned with these conventions on 2026-10-12 while swapping in bobby060/anylist-mcp (`security_opt`, `--streamableHttpPath`/`--sessionTimeout`, non-root `node` user, supergateway pinned to 4.1.0, `ANYLIST_MCP_REF` wired into the clone/checkout and pinned by default).

Note: the `gitea-mcp` service was added on 2026-10-25 wrapping [gitea.com/gitea/gitea-mcp](https://gitea.com/gitea/gitea-mcp). It uses a multi-stage Dockerfile (`golang:1.27-alpine` builds the static binary, `node:22-slim` runtime with supergateway pinned to 4.1.0, runs as `node` user, `ENTRYPOINT ["supergateway"]`). The stdio command is `gitea-mcp -t stdio`; the server reads `GITEA_HOST` and `GITEA_ACCESS_TOKEN` from the container environment, plus optional `GITEA_READONLY` / `GITEA_SCOPES` / `GITEA_TOOLS`. The wrapped source is pinned via `GITEA_MCP_REF` (defaults to the v1.11.0 commit `21f40d77`). The Gitea instance is fully configurable via `GITEA_HOST` — point it at gitea.com, a self-hosted instance, etc.

Note: the `actual-mcp` service was added on 2026-11-22 wrapping [s-stefanov/actual-mcp](https://github.com/s-stefanov/actual-mcp) (`npm i -g actual-mcp`, pinned via `ACTUAL_MCP_VERSION=1.15.1` by default, supergateway pinned to 4.1.0, non-root `node` user, `ENTRYPOINT ["supergateway"]`, stdio command `actual-mcp`). It is wrapped **read-only**: no `--enable-write` flag, so write tools (create/update/delete) are never registered. It reads `ACTUAL_SERVER_URL` (scheme required, as seen from inside the Docker network), `ACTUAL_PASSWORD`, and optional `ACTUAL_BUDGET_SYNC_ID` / `ACTUAL_BUDGET_ENCRYPTION_PASSWORD` from the container environment; `@actual-app/api` downloads a local copy of the budget into `ACTUAL_DATA_DIR=/data`, which is a named volume (`actual-data`). The Actual connection is lazy — it is opened on the first tool call, not at process start, so `initialize`/`tools/list` work even before the budget is reachable. If Actual runs on the Docker host, set `ACTUAL_HOSTNAME` in `.env` (see the routing note below) so the container reaches it via `extra_hosts` instead of hairpinning through the public reverse proxy.

Note: the `mealie-mcp` service was rebuilt on 2026-12-21 to run in the server's **native streamable-HTTP mode — no supergateway, no stdio, no runtime `uvx`** (same pattern as grist). `Dockerfile.mealie` is now multi-stage `python:3.12-slim`: a builder stage (with git) pip-installs the server pinned via the `MEALIE_MCP_REF` build arg (default commit `35b629f4`, 2026-11-28 — the PyPI release 0.1.0 is from 2026-07 and misses later security fixes) plus the MCP SDK pinned via `MCP_VERSION` (default `1.30.0`, from the server's uv.lock; its transport-security defaults are load-bearing). The runtime image copies `/install` into `/usr/local`, pre-compiles bytecode, runs as non-root uid 1000, `ENTRYPOINT ["mealie-mcp-server"]`. Config is env-based (no CLI flags): compose sets `MCP_TRANSPORT=streamable-http`, `MCP_HOST=0.0.0.0`, `MCP_PORT=8000` plus `MEALIE_BASE_URL` / `MEALIE_API_KEY`; the SDK default path is `/mcp`, matching the nginx `proxy_pass`, so `nginx/locations/mealie.conf` is unchanged except a comment. The `uv-cache` volume and the stray `image: mcp-supergateway:local` tag were removed. **The server health-checks Mealie at startup** (`GET /api/app/about` + `/api/users/self`, in `MealieClient.__init__`, acquired before uvicorn starts) and **exits if Mealie is unreachable or the API key is invalid** — the container crash-loops until both are fixed, unlike the old supergateway setup where only tool calls failed. The official MCP SDK only auto-enables DNS-rebinding (Host) protection for loopback binds, so binding `0.0.0.0` needs **no nginx Host rewrite** (unlike grist's fastmcp) — verified with a bogus `Host` header returning 200. Upstream has **no read-only mode**: all 62 tools are exposed, including full CRUD — treat the wrapper as write-capable. Verified 2026-12-21 locally (venv, real credentials from `.env` against `https://mealie.deynzer.de`): startup health check passed, `initialize` 4.8ms (SSE-formatted, **no `mcp-session-id` header** — `stateless_http=True`), `notifications/initialized` → 202 without a session id, `tools/list` 7ms (62 tools), live `tools/call` `get_categories` 64ms returning real data (3 categories), bad API key → exit 1. **Verified end to end on the host the same day** (after `docker compose up -d --build mealie-mcp`): the Mistral Mealie connector's `get_categories` returned the same 3 live categories through the gateway — the startup health check succeeded inside the container, so `MEALIE_BASE_URL` resolves fine from there on this host.

Note: the `grist-mcp` service was added on 2026-12-19 wrapping [nic01asFr/mcp-server-grist](https://github.com/nic01asFr/mcp-server-grist) (PyPI package `mcp-server-grist`, pinned via the `GRIST_MCP_VERSION=0.2.2` build arg — the v0.2.2 tag, commit `8b963889`; note the repo's default branch is `official`, not `main`). **It runs in the server's native streamable-HTTP mode — no supergateway, no stdio** (a deliberate deviation from the usual pattern): via supergateway every new MCP session spawned a fresh Python process taking 2.6–5.6s, which exceeded the ~2.5s timeout of Mistral's connector validation (observed as HTTP 499 in the nginx log); native mode answers `initialize` in ~4ms. `fastmcp` is pinned separately (`FASTMCP_VERSION=4.2.10`) because its transport-security Host validation is load-bearing: it returns **421 Misdirected Request** for non-localhost `Host` headers, so `nginx/locations/grist.conf` rewrites `Host` to `127.0.0.1:8000`. Image is `python:3.12-slim` + pip, non-root user (uid 1000), `ENTRYPOINT ["mcp-server-grist"]`, command flags `--transport streamable-http --host 0.0.0.0 --port 8000 --path /mcp` (0.0.0.0 is safe: no ports published, only nginx reaches the container; serves `/mcp`, matching the nginx `proxy_pass`). It reads `GRIST_API_KEY` (required for tool calls) and optional `GRIST_API_URL` (default `https://docs.getgrist.com/api`, must include the `/api` suffix; `GRIST_API_HOST` is accepted as a fallback upstream) from the container environment. The Grist client is created lazily on the first tool call, so `initialize`/`tools/list` work even without a valid key. Upstream has **no read-only mode**: all 54 tools are exposed, including full CRUD on records/documents/tables/columns, webhooks, and access management — treat the wrapper as write-capable. Verified 2026-12-19: the supergateway variant ran end to end through `https://mcp.deynzer.de/grist` (401 without token, `initialize` + `mcp-session-id`, `tools/list`, live `tools/call` `list_organizations` returning 2 organizations from grist.allmende-gufi.de); the native variant is verified locally (initialize 3.6ms with session header, `tools/list` 8.6ms, tolerates missing `Accept`/`clientInfo`, Host-validation behavior confirmed) but has **not yet been run end to end on the host** — re-run the smoke test after deploying it.

Note: `SUPERGATEWAY_VERSION` was bumped from 4.1.0 to **4.5.0** on 2026-12-21 in `Dockerfile.anylist`, `Dockerfile.gitea` and `Dockerfile.actual` (security fixes in 4.2.0–4.5.0: credential leak on cross-origin redirects, SSE session validation, DNS-rebinding/browser-origin protection). Release-notes review found no impact on this setup: the new browser/Origin protections only refuse browser pages and loopback reaches, while these gateways are reached by nginx over the Docker network with no `Origin` header (explicitly in the unaffected test matrix); no flags or defaults we use changed. Two cosmetic differences to expect in logs/responses: a one-line startup `WARNING: No API key is set` (4.2.2+, because the wrappers bind 0.0.0.0 without `--apiKey` — safe here since no ports are published) and empty-body answers (`202` notifications, session `DELETE`) no longer carrying a `Content-Type` header (4.2.3+). Verified 2026-12-21 on the host via the Mistral connectors (one live read-only tool call each, through the gateway): anylist `recipes` list → 5 recipes, gitea `list_my_repos` → real repos (first end-to-end run of the gitea half), actual `get_grouped_categories` → real budget categories (first end-to-end run of the actual half). Optional features now available if ever wanted: `--apiKey` (shared secret nginx→wrapper), `--tools`/`--toolPrefix`/`--toolName` (gateway-level tool filtering), `--healthCheck`, `processSharing` (config file only, warm process pool).

Note: on 2026-12-21 `mealie-mcp` and `actual-mcp` gained `extra_hosts` entries mapping their public hostnames to `host-gateway`, so container API calls reach the Docker host directly instead of hairpinning through the public reverse proxy. Background: the host's resolver answers its own local domains with 127.0.0.1 (which a default-DNS container would call itself on), so the old workaround was pointing the container at a public resolver (`dns: 1.1.1.1`) and letting calls hairpin out through the front nginx. The concrete hostnames live in the gitignored `.env` as `MEALIE_HOSTNAME` / `ACTUAL_HOSTNAME` (interpolated into `extra_hosts` in docker-compose.yml; placeholders in `.env.example`) — keep them out of committed files. The mapping is only correct while those services run on the Docker host. **Deploy verification pending**: after recreating the two services, confirm the mealie startup health check passes, re-run the connector smoke tests, and check in-container resolution now returns the docker0 gateway IP. Watch for the host firewall blocking container→host traffic on the service ports via the docker0 interface.

## Rules and constraints

- **Never commit** `.env` or `auth/`. Keep both in `.gitignore`.
- **Never publish wrapper ports** or bind them to the host. nginx is the only entry point.
- **Keep per-server credentials separate.** One token file (`auth/<name>.tokens`) per server; do not share tokens across servers. Token files are plaintext secrets: keep them `chmod 600` inside the gitignored `auth/` directory.
- **Keep `proxy_set_header Authorization ""` and `proxy_set_header X-MCP-PROXY-PASS ""`** in every location block.
- **Keep streaming settings** in location blocks (`proxy_buffering off`, `proxy_http_version 1.1`, `Connection ""`, long read timeouts). Buffering breaks MCP streaming responses.
- **Pin versions** when asked to harden: `SUPERGATEWAY_VERSION` build arg, the Mealie MCP server via the `MEALIE_MCP_REF` build arg in `Dockerfile.mealie` (pinned to a commit by default, together with the MCP SDK via `MCP_VERSION`), the Grist MCP server via `GRIST_MCP_VERSION` / `FASTMCP_VERSION` in `Dockerfile.grist`, and the AnyList MCP source via `ANYLIST_MCP_REF` in `Dockerfile.anylist` (wired into the clone/checkout and pinned to a commit by default). The wrapper container holds real API keys and exposes write-capable tools, so avoid unpinned third-party code where practical.
- Prefer well-maintained, source-visible dependencies. A stdio-to-HTTP wrapper previously considered (`mcp-streamablehttp-proxy`) was rejected because it has had no release in over a year and its repository is gone. Check release dates and repo activity before adding any new wrapper or proxy.
- The `X-MCP-PROXY-PASS` token is sent in clear text over plain HTTP. If the user exposes this beyond localhost/VPN, add TLS (nginx certificate, or Caddy / Tailscale Serve in front) rather than weakening anything else.

## Verified end to end (2026-10-12, against `/anylist`)

- Auth mechanism changed 2026-10-12: Basic auth replaced by per-server `X-MCP-PROXY-PASS` tokens (the deployment environment strips `Authorization` headers). Expected behavior is unchanged — `401` without a token, `404` on an unknown path, `200` with the correct token — but re-run the smoke test to re-verify.
- `--outputTransport streamableHttp` selects Streamable HTTP output as expected: `initialize` returns an SSE (`data: {...}`) response plus an `mcp-session-id` header; follow-up requests (`notifications/initialized` → `202`, `tools/list`, `tools/call`) sent with that session id work.
- supergateway does not reject the default `Host` header (no 403s through nginx).
- `--stateful` keeps one stdio process per `mcp-session-id`; sequential `tools/call`s in one session reuse the same AnyList connection.
- The AnyList server was swapped 2026-10-12 from davidashman/anylist-mcp to bobby060/anylist-mcp (pinned at commit `60763f6`, run as `node src/server.js`). Verified over stdio with real credentials: `initialize`, `tools/list` (5 grouped tools: `health_check`, `shopping`, `recipes`, `meal_plan`, `recipe_collections`), `health_check`, `shopping` → `list_lists`, and `shopping` → `list_items` with an explicit `list_name` all returned live account data. It reads `ANYLIST_USERNAME` / `ANYLIST_PASSWORD` / `ANYLIST_LIST_NAME` from the container environment.
- Despite its README, bobby060/anylist-mcp has **no** built-in "Groceries" default: a shopping call that omits `list_name` fails with `No list name provided and no default list configured` when `ANYLIST_LIST_NAME` is unset — and even `shopping` → `list_lists` goes through the same check, so the variable must name a list that exists. It is only a fallback: a per-call `list_name` always wins, and the server works across all lists.
- With `ANYLIST_LIST_NAME` set but multiple lists in the account, `shopping` → `list_items` without `list_name` attempts interactive elicitation ("Which list?"); clients without elicitation support get a clean error asking for `list_name`. Agents should pass `list_name` explicitly.
- The old flat tool names (`get_lists`, `get_list_items`, `get_recipes`, `get_meal_plan`, …) are gone; call sites must use the grouped tools with an `action` parameter.
- The anylist service now sets `--streamableHttpPath /mcp` explicitly (same as the supergateway default it had before), matching the nginx `proxy_pass .../mcp`.

## Known uncertainties (verify before relying on them)

- Stateless mode (without `--stateful`) may spawn a new stdio process per request (slow with `uvx`). Not confirmed either way. Idle sessions expire after `--sessionTimeout` (10 minutes); clients should re-initialize. (Only affects the remaining supergateway-wrapped servers: anylist, gitea, actual.)
- Token rotation needs an nginx reload: `auth/<name>.tokens` is `include`d by a `map` at config-load time, not read per request like htpasswd was. After `add-auth.sh`, run `docker compose exec nginx nginx -s reload`.

When you resolve one of these, update this section to say what was verified and how.

## Possible next steps

- Add TLS if remote access is needed.
- Add `limit_req` (or fail2ban) for failed-login throttling if the port is exposed beyond a trusted network.
- Optionally add a merged-tools aggregator in front of the wrappers. This is only worth it if per-agent URLs become annoying.
