# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this project is

A small, private, self-hosted gateway for MCP (Model Context Protocol) servers, run with Docker Compose.

- Each **stdio-based MCP server** is wrapped by [supergateway](https://github.com/supercorp-ai/supergateway) so it is reachable over **Streamable HTTP**.
- **nginx** is the single public entry point (port `48080`). It routes by path (`/<name>`) to the matching wrapper and enforces **token auth via the `X-MCP-PROXY-PASS` header, with a separate token per wrapped server** (the deployment environment strips `Authorization` headers, so HTTP Basic auth cannot be used).
- Currently wrapped: Mealie (`https://github.com/rldiao/mealie-mcp-server`) at `/mealie`, AnyList (`https://github.com/bobby060/anylist-mcp`) at `/anylist`, Gitea (`https://gitea.com/gitea/gitea-mcp`) at `/gitea`, Actual Budget (`https://github.com/s-stefanov/actual-mcp`) at `/actual`, Grist (`https://github.com/nic01asFr/mcp-server-grist`) at `/grist`.

This is for one person's private use. Prefer simple, auditable solutions over feature-rich ones. Do not introduce a heavy gateway or orchestration layer unless asked. Keep concrete hostnames and credentials out of committed files — they live in the gitignored `.env`.

## Layout

```
docker-compose.yml           # one service per wrapped server, plus nginx
.env.example                 # template for .env (secrets); .env itself is never committed
add-auth.sh                  # creates/rotates auth/<name>.tokens and prints the X-MCP-PROXY-PASS header once
Dockerfile.<name>            # one image per wrapped server (see Service notes)
nginx/nginx.conf             # main nginx config; includes nginx/locations/*.conf
nginx/locations/<name>.conf  # one location block per wrapped server
auth/                        # generated token files (gitignored, mounted read-only into nginx)
```

## How requests flow

```
client --(X-MCP-PROXY-PASS: <token>)--> nginx:48080/<name> --> <name>-mcp:8000/mcp (supergateway) --stdio--> MCP server process
```

`mealie-mcp` and `grist-mcp` are the exceptions: they serve streamable HTTP natively (no supergateway, no stdio) — see Service notes.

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

1. **Dockerfile:** add `Dockerfile.<name>` — `node:22-slim` + git + `npm install -g supergateway`, then install/build the wrapped server. For servers with a native streamable-HTTP mode, consider skipping supergateway entirely — see Service notes (`python:3.12-slim`, pinned at build, env- or flag-configured, `ENTRYPOINT` the server itself).
2. **Compose:** add a service named `<name>-mcp` with `build: { context: ., dockerfile: Dockerfile.<name> }`. Set `--stdio "<command>"`, `--outputTransport streamableHttp`, `--port 8000`, `--streamableHttpPath /mcp`, plus the `--stateful` flags used by the existing services. Pass its secrets via `environment:` from `.env` using `${VAR:?message}`. Do **not** publish ports.
3. **nginx:** copy `nginx/locations/mealie.conf` to `nginx/locations/<name>.conf`; change the location path, the token-map variable (`$<name>_token_ok`), and the upstream host name. Use an exact-match `location = /<name>`. Also add a `map $http_x_mcp_proxy_pass $<name>_token_ok { default 0; include /etc/nginx/auth/<name>.tokens; }` block to `nginx/nginx.conf`.
4. **Auth:** run `bash add-auth.sh <name>` and give the printed `X-MCP-PROXY-PASS` header to the user. Never invent, log, or commit credentials. Reload nginx so the new token file is read: `docker compose exec nginx nginx -s reload`.
5. **Env:** add any new variables to `.env.example` (placeholders only).
6. Reload nginx, run the smoke test, and confirm 401 without a token and that one server's token does **not** work on another server's path.

## Service notes

Durable per-service facts. Keep this section free of dates and incident history.

- **`mealie-mcp`** — native streamable-HTTP, no supergateway. `python:3.12-slim`, non-root uid 1000, `ENTRYPOINT ["mealie-mcp-server"]`, env config (`MCP_TRANSPORT=streamable-http`, `MCP_HOST=0.0.0.0`, `MCP_PORT=8000`, `MEALIE_BASE_URL`, `MEALIE_API_KEY`), serves `/mcp`. Pinned at build via `MEALIE_MCP_REF` (commit) and `MCP_VERSION` (MCP SDK — its transport-security defaults are load-bearing). **Health-checks Mealie at startup and exits if Mealie is unreachable or the API key is invalid** — the container crash-loops until both are fixed. Stateless (`stateless_http=True`): no `mcp-session-id` header. No nginx Host rewrite needed (the SDK only validates Host on loopback binds). Upstream has no read-only mode: all 62 tools including full CRUD — treat as write-capable.
- **`grist-mcp`** — native streamable-HTTP, no supergateway. `python:3.12-slim`, non-root uid 1000, `ENTRYPOINT ["mcp-server-grist"]`, flags `--transport streamable-http --host 0.0.0.0 --port 8000 --path /mcp`. Pinned via `GRIST_MCP_VERSION` and `FASTMCP_VERSION` — load-bearing: fastmcp answers **421 Misdirected Request** for non-localhost `Host` headers, so `nginx/locations/grist.conf` rewrites `Host` to `127.0.0.1:8000`; keep that rewrite. Reads `GRIST_API_KEY` (required for tool calls) and optional `GRIST_API_URL` (must include the `/api` suffix). Client is created lazily on the first tool call. No read-only mode: 54 tools including full CRUD — treat as write-capable.
- **`anylist-mcp`** — supergateway → `node src/server.js`. Reads `ANYLIST_USERNAME` / `ANYLIST_PASSWORD` / `ANYLIST_LIST_NAME`; source pinned via `ANYLIST_MCP_REF`. Tools are grouped with an `action` parameter (the old flat tool names are gone). `ANYLIST_LIST_NAME` must name an existing list — it is the fallback for calls that omit `list_name`, and even `list_lists` goes through that check. Agents should pass `list_name` explicitly: without it, accounts with multiple lists trigger interactive elicitation, which clients without elicitation support get back as an error.
- **`gitea-mcp`** — supergateway → `gitea-mcp -t stdio`. Reads `GITEA_HOST` (any Gitea instance) and `GITEA_ACCESS_TOKEN`, plus optional `GITEA_READONLY` / `GITEA_SCOPES` / `GITEA_TOOLS`. Source pinned via `GITEA_MCP_REF`.
- **`actual-mcp`** — supergateway → `actual-mcp`, wrapped **read-only** (no `--enable-write`, so write tools are never registered). Reads `ACTUAL_SERVER_URL` (scheme required, as seen from inside the Docker network), `ACTUAL_PASSWORD`, optional `ACTUAL_BUDGET_SYNC_ID` / `ACTUAL_BUDGET_ENCRYPTION_PASSWORD`; pinned via `ACTUAL_MCP_VERSION`. `@actual-app/api` keeps a local budget copy in `ACTUAL_DATA_DIR=/data` (named volume `actual-data`). The connection is lazy (opened on the first tool call), so `initialize`/`tools/list` work even when the budget is unreachable. Runs from the config file `supergateway/actual.json` (mounted read-only into the container) with `processSharing: "all"` and `minProcesses: 1`: one warm shared process for all clients instead of one per session — a single handle on the budget file in `/data`, no per-session respawn and full re-sync, and session cleanup never signals the process. Requires supergateway >= 4.5.0; these settings are config-file only.
- **supergateway wrappers (anylist, gitea, actual)** — `SUPERGATEWAY_VERSION` pinned. `--stateful` keeps one stdio process per `mcp-session-id`. Expect a one-line startup `WARNING: No API key is set` (they bind 0.0.0.0 without `--apiKey`; safe — no ports are published) and empty-body answers (`202` notifications, session `DELETE`) without a `Content-Type` header. nginx reaches them over the Docker network with no `Origin` header, which the browser/Origin protections added in supergateway 4.2–4.5 do not affect.
- **Host routing (mealie, actual)** — `extra_hosts` maps their public hostnames to `host-gateway` so container API calls reach the Docker host directly instead of hairpinning through the public reverse proxy. Needed because the host's resolver answers its own local domains with 127.0.0.1 (a default-DNS container would call itself). The concrete hostnames live in the gitignored `.env` as `MEALIE_HOSTNAME` / `ACTUAL_HOSTNAME` (interpolated in docker-compose.yml; placeholders in `.env.example`) — keep them out of committed files. Only correct while those services run on the Docker host. If calls stop working, check the host firewall on the docker0 interface.

## Rules and constraints

- **Never commit** `.env` or `auth/`. Keep both in `.gitignore`.
- **Never publish wrapper ports** or bind them to the host. nginx is the only entry point.
- **Keep per-server credentials separate.** One token file (`auth/<name>.tokens`) per server; do not share tokens across servers. Token files are plaintext secrets: keep them `chmod 600` inside the gitignored `auth/` directory.
- **Keep `proxy_set_header Authorization ""` and `proxy_set_header X-MCP-PROXY-PASS ""`** in every location block.
- **Keep streaming settings** in location blocks (`proxy_buffering off`, `proxy_http_version 1.1`, `Connection ""`, long read timeouts). Buffering breaks MCP streaming responses.
- **Pin versions** when asked to harden: `SUPERGATEWAY_VERSION` build arg, the Mealie MCP server via `MEALIE_MCP_REF` / `MCP_VERSION` in `Dockerfile.mealie`, the Grist MCP server via `GRIST_MCP_VERSION` / `FASTMCP_VERSION` in `Dockerfile.grist`, and the AnyList MCP source via `ANYLIST_MCP_REF` in `Dockerfile.anylist`. The wrapper containers hold real API keys and expose write-capable tools, so avoid unpinned third-party code where practical.
- Prefer well-maintained, source-visible dependencies; check release dates and repo activity before adding any new wrapper or proxy.
- The `X-MCP-PROXY-PASS` token is sent in clear text over plain HTTP. If the user exposes this beyond localhost/VPN, add TLS (nginx certificate, or Caddy / Tailscale Serve in front) rather than weakening anything else.

## Known uncertainties (verify before relying on them)

- Stateless mode (without `--stateful`) may spawn a new stdio process per request. Not confirmed either way. Idle sessions expire after `--sessionTimeout` (10 minutes); clients should re-initialize. (Only affects the supergateway-wrapped servers: anylist, gitea, actual.)
- Token rotation needs an nginx reload: `auth/<name>.tokens` is `include`d by a `map` at config-load time, not read per request. After `add-auth.sh`, run `docker compose exec nginx nginx -s reload`.

## Possible next steps

- Add TLS if remote access is needed.
- Add `limit_req` (or fail2ban) for failed-login throttling if the port is exposed beyond a trusted network.
- Optionally add a merged-tools aggregator in front of the wrappers. This is only worth it if per-agent URLs become annoying.
