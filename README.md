# MCP Zoo

A small, private, self-hosted gateway for [MCP](https://modelcontextprotocol.io) (Model Context Protocol) servers. Stdio-based MCP servers are wrapped by [supergateway](https://github.com/supercorp-ai/supergateway) and exposed over Streamable HTTP (the Mealie and Grist servers run in their native streamable-HTTP mode instead), with **nginx** as the single entry point enforcing per-server token auth via the `X-MCP-PROXY-PASS` header (the deployment environment strips `Authorization` headers, so HTTP Basic auth cannot be used).

Currently wrapped: the [Mealie MCP server](https://github.com/rldiao/mealie-mcp-server) at `/mealie`, the [AnyList MCP server](https://github.com/bobby060/anylist-mcp) at `/anylist`, the [Gitea MCP server](https://gitea.com/gitea/gitea-mcp) at `/gitea`, the [Actual Budget MCP server](https://github.com/s-stefanov/actual-mcp) at `/actual`, and the [Grist MCP server](https://github.com/nic01asFr/mcp-server-grist) at `/grist`.

## Architecture

```
client ──(X-MCP-PROXY-PASS: <token>)──▶ nginx:48080/<name> ──▶ <name>-mcp:8000/mcp (supergateway) ──stdio──▶ MCP server
```

- **nginx** is the only exposed port (`48080`). Wrapper containers publish no ports.
- Each wrapped server has its **own token** — one token file (`auth/<name>.tokens`) per server.
- nginx verifies the `X-MCP-PROXY-PASS` token, then strips it (and any `Authorization` header) before proxying; wrapped servers never see gateway credentials.
- Responses may be SSE-formatted (`data: {...}` lines) — that's normal for Streamable HTTP.
- The Grist and Mealie servers run in their **native streamable-HTTP mode** (no supergateway): one long-lived process answering in milliseconds. This is required because Mistral's connector validation times out at ~2.5s while a per-session Python spawn behind supergateway takes longer. nginx rewrites the `Host` header on `/grist` because fastmcp's transport security rejects non-localhost values (421); `/mealie` needs no rewrite — the official MCP SDK only auto-enables Host validation for loopback binds, and mealie-mcp binds `0.0.0.0`. Note that mealie-mcp health-checks Mealie at startup and exits if it is unreachable or the API key is invalid.

## Prerequisites

- Docker with Compose plugin
- A running [Mealie](https://github.com/mealie-recipes/mealie) instance (or another MCP server you want to wrap)
- Mealie API token (Settings → API Tokens in Mealie)
- An [AnyList](https://www.anylist.com/) account (email + password)
- A [Gitea](https://about.gitea.com) instance (gitea.com or self-hosted) and a personal access token (Settings → Applications → Generate New Token)
- An [Actual Budget](https://actualbudget.org) server and its login password
- A [Grist](https://www.getgrist.com) account (docs.getgrist.com or self-hosted) and an API key (Profile Settings → API)

## Quick start

1. **Configure environment**

   ```bash
   cp .env.example .env
   # Edit .env and set MEALIE_BASE_URL, MEALIE_API_KEY, ANYLIST_USERNAME, ANYLIST_PASSWORD, GITEA_HOST, GITEA_ACCESS_TOKEN, ACTUAL_SERVER_URL, ACTUAL_PASSWORD, GRIST_API_KEY
   ```

2. **Create a gateway token**

   ```bash
   bash add-auth.sh mealie
   ```

   Save the printed `X-MCP-PROXY-PASS` header — it is shown only once.

3. **Start the stack**

   ```bash
   docker compose up -d --build
   ```

4. **Smoke test**

   ```bash
   curl -H "X-MCP-PROXY-PASS: <token>" -X POST http://localhost:48080/mealie \
     -H "Content-Type: application/json" \
     -H "Accept: application/json, text/event-stream" \
     -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}'
   ```

   Expected: no token → `401`; unknown path → `404`; valid token → MCP `initialize` result.

## Connecting an MCP client

Point your MCP client at:

```
URL:      http://<host>:48080/mealie     # Mealie
          http://<host>:48080/anylist   # AnyList
          http://<host>:48080/gitea     # Gitea
          http://<host>:48080/actual    # Actual Budget
          http://<host>:48080/grist     # Grist
Header:   X-MCP-PROXY-PASS: <token from add-auth.sh>
```

If the client supports custom headers, send:

```
X-MCP-PROXY-PASS: <token>
Accept: application/json, text/event-stream
```

## Configuration

### Environment variables (`.env`)

| Variable | Required | Description |
|---|---|---|
| `MEALIE_BASE_URL` | Yes | Base URL of your Mealie instance (e.g. `https://mealie.example.com`) |
| `MEALIE_API_KEY` | Yes | Mealie API token. The server health-checks Mealie at startup and exits if unreachable or the key is invalid (container crash-loops until fixed) |
| `MEALIE_MCP_REF` | No | Build arg (in `Dockerfile.mealie`, not `.env`): pin the Mealie MCP server to a specific commit, e.g. `docker compose build --build-arg MEALIE_MCP_REF=<sha> mealie-mcp` |
| `ANYLIST_USERNAME` | Yes | AnyList account email |
| `ANYLIST_PASSWORD` | Yes | AnyList account password |
| `ANYLIST_LIST_NAME` | Yes | Default shopping list for calls that omit `list_name` |
| `GITEA_HOST` | Yes | Gitea instance URL (e.g. `https://gitea.com` or self-hosted) |
| `GITEA_ACCESS_TOKEN` | Yes | Gitea personal access token (Settings → Applications → Generate New Token) |
| `GITEA_READONLY` | No | Set to `true` to hide write tools (create/update/delete) |
| `GITEA_SCOPES` | No | Comma-separated tool scopes to expose (e.g. `issue,pull_request,repository`) |
| `GITEA_TOOLS` | No | Comma-separated individual tool names to expose |
| `ACTUAL_SERVER_URL` | Yes | URL of the Actual server as seen from inside the Docker network, with scheme (e.g. `http://actual.lan:5006`) |
| `ACTUAL_PASSWORD` | Yes | Login password of the Actual server |
| `ACTUAL_BUDGET_SYNC_ID` | No | Budget sync ID; when unset the first budget on the server is used |
| `ACTUAL_BUDGET_ENCRYPTION_PASSWORD` | No | Only for end-to-end encrypted budget files |
| `GRIST_API_KEY` | Yes | Grist API key (Profile Settings → API in Grist) |
| `GRIST_API_URL` | No | Grist instance API URL including the `/api` suffix; defaults to `https://docs.getgrist.com/api` |

### Restricting to localhost

Edit `docker-compose.yml` and change the nginx port mapping:

```yaml
ports:
  - "127.0.0.1:48080:48080"
```

## Adding a new MCP server

1. **Dockerfile** — add `Dockerfile.<name>`: `node:22-slim` + git + `npm install -g supergateway`, then install/build the wrapped server (for the TypeScript AnyList server: clone the repo, `npm install && npm run build`).

2. **Compose** — add a `<name>-mcp` service to `docker-compose.yml`:

   ```yaml
   <name>-mcp:
     build:
       context: .
       dockerfile: Dockerfile.<name>
     restart: unless-stopped
     security_opt:
       - no-new-privileges:true
     command:
       - --stdio
       - "<command to run the MCP server>"
       - --outputTransport
       - streamableHttp
       - --port
       - "8000"
       - --streamableHttpPath
       - /mcp
       - --stateful
       - --sessionTimeout
       - "600000"
     environment:
       VAR_NAME: ${VAR_NAME:?set VAR_NAME in .env}
     # No ports published.
   ```

   If the Dockerfile has no `ENTRYPOINT`, prefix the command with `supergateway`. For the AnyList server ([davidashman/anylist-mcp](https://github.com/davidashman/anylist-mcp)) the stdio command is `node dist/index.js` and the secrets are `ANYLIST_EMAIL` / `ANYLIST_PASSWORD`. The existing `anylist-mcp` service predates some of these conventions (no `security_opt`, no `--streamableHttpPath`/`--sessionTimeout`, runs as root) — align it when convenient.

3. **nginx** — copy `nginx/locations/mealie.conf` to `nginx/locations/<name>.conf`, and update:
   - `location = /<name>`
   - `if ($<name>_token_ok = 0) { return 401; }`
   - `set $upstream "<name>-mcp:8000"`
   Also add a `map $http_x_mcp_proxy_pass $<name>_token_ok { default 0; include /etc/nginx/auth/<name>.tokens; }` block to `nginx/nginx.conf`.

4. **Auth** — create the token:

   ```bash
   bash add-auth.sh <name>
   ```

   Reload nginx so it reads the new token file: `docker compose exec nginx nginx -s reload`.

5. **Env** — add any new variables to `.env.example` (placeholders only).

6. **Reload and verify**:

   ```bash
   docker compose up -d
   docker compose exec nginx nginx -s reload
   # Run the smoke test against /<name>
   ```

## Common commands

```bash
docker compose up -d --build        # start / rebuild
docker compose logs -f mealie-mcp   # wrapper logs (first place to look when something fails)
docker compose logs -f nginx
docker compose exec nginx nginx -t  # validate nginx config
docker compose restart nginx        # pick up new/changed location files and token files
bash add-auth.sh <name> [--add]     # create or rotate a token (prints the header once)
```

## Security notes

- **The `X-MCP-PROXY-PASS` token over plain HTTP** is sent in clear text. Keep this on localhost or a trusted VPN. For remote access, add TLS (nginx certificate, or put Caddy / Tailscale Serve in front).
- **Never commit** `.env` or `auth/` — both are gitignored.
- **One token per server** — don't share token files across servers. Token files are plaintext secrets; keep them `chmod 600` inside the gitignored `auth/` directory.
- Wrapper containers publish no ports. `no-new-privileges` is set on all wrappers.
- nginx strips the `X-MCP-PROXY-PASS` header (and any `Authorization` header) before proxying to the wrapped server.

## Troubleshooting

| Symptom | Check |
|---|---|
| `401 Unauthorized` | Wrong or missing `X-MCP-PROXY-PASS` token, or `auth/<name>.tokens` missing. Re-run `add-auth.sh`, then reload nginx (`docker compose exec nginx nginx -s reload`). |
| `404 Not Found` | Wrong path, or `nginx/locations/<name>.conf` not mounted. Restart nginx. |
| `502 Bad Gateway` | Wrapper container is down or crashing. Check `docker compose logs -f <name>-mcp`. |
| Wrapper exits at start | Check `supergateway --help` flags; verify the stdio command runs. For `mealie-mcp` (native mode): the server health-checks Mealie at startup (`/api/app/about` + `/api/users/self`) and exits if Mealie is unreachable from the container or the API key is invalid — check `docker compose logs -f mealie-mcp`. |
| No data from Mealie | Verify `MEALIE_BASE_URL` and `MEALIE_API_KEY` in `.env`; check wrapper logs. The Mealie MCP server has no read-only mode — all write tools are exposed. |
| No data from AnyList | Verify `ANYLIST_USERNAME` and `ANYLIST_PASSWORD` in `.env`; check wrapper logs (`docker compose logs -f anylist-mcp`). |
| No data from Gitea | Verify `GITEA_HOST` and `GITEA_ACCESS_TOKEN` in `.env`; check wrapper logs (`docker compose logs -f gitea-mcp`). Token needs at least read access to the repos you query. |
| No data from Actual | Verify `ACTUAL_SERVER_URL` and `ACTUAL_PASSWORD` in `.env`; check wrapper logs (`docker compose logs -f actual-mcp`). |
| No data from Grist | Verify `GRIST_API_KEY` (and `GRIST_API_URL` for self-hosted) in `.env`; check wrapper logs (`docker compose logs -f grist-mcp`). The Grist MCP server has no read-only mode — all write tools are exposed. |
| nginx won't start | Run `docker compose exec nginx nginx -t` to validate config. |

## Project layout

```
docker-compose.yml           # one supergateway service per wrapped server, plus nginx
.env.example                 # template for .env (secrets); .env itself is never committed
add-auth.sh                  # creates/rotates auth/<name>.tokens and prints the X-MCP-PROXY-PASS header once
Dockerfile.<name>            # one image per wrapped server (Dockerfile.mealie, Dockerfile.anylist, Dockerfile.gitea, Dockerfile.actual, Dockerfile.grist)
nginx/nginx.conf             # main nginx config; includes nginx/locations/*.conf
nginx/locations/<name>.conf  # one location block per wrapped server
auth/                        # generated token files (gitignored, mounted read-only into nginx)
AGENTS.md                    # guidance for AI coding agents working in this repo
```

## License

Private use. See individual upstream projects for their licenses:
- [supergateway](https://github.com/supercorp-ai/supergateway)
- [mealie-mcp-server](https://github.com/rldiao/mealie-mcp-server)
- [Mealie](https://github.com/mealie-recipes/mealie)
- [anylist-mcp](https://github.com/bobby060/anylist-mcp)
- [AnyList](https://www.anylist.com/)
- [gitea-mcp](https://gitea.com/gitea/gitea-mcp)
- [Gitea](https://about.gitea.com)
- [actual-mcp](https://github.com/s-stefanov/actual-mcp)
- [Actual Budget](https://actualbudget.org)
- [mcp-server-grist](https://github.com/nic01asFr/mcp-server-grist)
- [Grist](https://www.getgrist.com)
