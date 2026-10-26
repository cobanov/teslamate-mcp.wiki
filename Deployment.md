# Deployment

Two transports. Pick by where the client runs.

- **stdio** — the client launches the server as a subprocess. Local clients like Claude Desktop and Cursor. No network, no auth needed.
- **HTTP** — the server runs somewhere and clients connect over the network. Set `AUTH_TOKEN`.

## Docker Compose

```bash
cp env.example .env
# set DATABASE_URL, and AUTH_TOKEN if this is reachable by anything but you
docker compose up -d
```

The MCP endpoint is `http://localhost:8888/mcp` and the health probe is `http://localhost:8888/health`.

The bundled `docker-compose.yml` passes only `DATABASE_URL`, `AUTH_TOKEN`, `REPORT_TIMEZONE`, `ENABLE_CHARGING_WRITES`, and `LOG_LEVEL` into the container. To use any other setting, such as `CF_ACCESS_TEAM_DOMAIN`, `CF_ACCESS_AUD`, or `MAP_TILES`, add it to the `environment:` block.

## Prebuilt images

Multi-arch images (`linux/amd64`, `linux/arm64`) are published to GHCR on every tagged release:

```bash
docker run -d --name teslamate-mcp \
  -e DATABASE_URL='postgresql://teslamate:…@db-host:5432/teslamate' \
  -e AUTH_TOKEN='…' \
  -p 8888:8888 \
  ghcr.io/cobanov/teslamate-mcp:latest
```

Pin a version (`:0.17.0`, `:0.17`) rather than `:latest` for anything you depend on.

## Running next to TeslaMate

If TeslaMate itself runs in Docker on the same host, the simplest arrangement is a compose file beside it. TeslaMate typically publishes its database on host port `5433`, so from a container on the same host:

```yaml
services:
  teslamate-mcp:
    image: ghcr.io/cobanov/teslamate-mcp:latest
    container_name: teslamate-mcp
    restart: unless-stopped
    ports:
      - "8888:8888"
    environment:
      DATABASE_URL: postgresql://teslamate:PASSWORD@HOST:5433/teslamate
      AUTH_TOKEN: ${AUTH_TOKEN}
      REPORT_TIMEZONE: Europe/Istanbul
```

Joining TeslaMate's own compose network instead lets you use the internal hostname and port (`@database:5432`) and avoids publishing the database port at all.

## Connecting a client

**stdio** — point the client at the checkout:

```json
{
  "mcpServers": {
    "teslamate": {
      "command": "uv",
      "args": ["--directory", "/path/to/teslamate-mcp", "run", "teslamate-mcp", "stdio"]
    }
  }
}
```

The server reads `.env` from its working directory, which is why `--directory` matters.

**HTTP** — give the client the endpoint and the bearer token:

```json
{
  "mcpServers": {
    "teslamate": {
      "url": "http://your-host:8888/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

Both `/mcp` and `/mcp/` are served directly, so a client that saved either form keeps working.

## Exposure

The database behind this holds every trip you have taken, with coordinates and timestamps. Think about that before putting it on the public internet.

Safer options, roughly in order:

1. **Private network only** — a VPN or an overlay network such as Tailscale. The port is never published publicly, and `AUTH_TOKEN` is a second layer rather than the only one.
2. **Reverse proxy with an identity layer** in front — Cloudflare Access, an OAuth proxy, or mTLS.
3. **Public with only a bearer token** — workable, but the token is then the single thing between the internet and your location history. Use a long random one from `teslamate-mcp gen-token`, and rotate it if it ever lands in a config file you shared.

## claude.ai and Cloudflare Access

claude.ai and Claude Desktop custom connectors sign in with OAuth and cannot send a static bearer token. With Cloudflare in front of the server there are two ways in:

1. **Cloudflare MCP Server Portal.** The portal handles OAuth for the client and sends `AUTH_TOKEN` upstream as a custom header. It rewrites `ui://` resource URIs, so the `show_*` charts do not render through it; the tools return plain rows instead.
2. **Cloudflare Access application, directly (0.11.0+).** Put a self-hosted Access application with Managed OAuth in front of the server's hostname, and set `CF_ACCESS_TEAM_DOMAIN` and `CF_ACCESS_AUD` on the server. Access adds a signed `Cf-Access-Jwt-Assertion` header to each request it lets through, and the server verifies it. The client reaches the server itself, so the charts render.

`AUTH_TOKEN` keeps working alongside Access, so both paths can run at once. A request to `/mcp` needs either the bearer token or a valid Access assertion; anything else gets `401`. [Unraid Deployment](Unraid-Deployment) walks through both with the dashboard fields (the direct path is Phase 3b), and [Configuration](Configuration) covers the two settings.

## Database role

Point `DATABASE_URL` at a dedicated read-only role, not at TeslaMate's own `teslamate` user — TeslaMate's Compose makes that one a **superuser**, and a superuser connection turns `run_sql` into an arbitrary file-read primitive inside the database container even though every write is still blocked. [Configuration](Configuration) has the `CREATE ROLE` snippet; [SECURITY.md](https://github.com/cobanov/teslamate-mcp/blob/main/SECURITY.md) explains the reasoning.

## Health checks

`GET /health` performs a real database round-trip and returns `503` when the database is unreachable, so orchestrators see a container that cannot serve as unhealthy. The image's built-in `HEALTHCHECK` already uses it.

```bash
curl -s http://localhost:8888/health
# {"status":"ok","version":"0.17.0","database":"ok"}
```

## Troubleshooting

**Container is healthy but every call fails** — should not happen since the probe checks the database, but if `/health` reports `"status": "degraded"`, read the `detail` field. It is usually a `DATABASE_URL` pointing at `localhost` from inside a container, where `localhost` is the container itself.

**A tool call hangs** — every query is bounded by `STATEMENT_TIMEOUT_MS` (30s by default). If you are hitting it on a large database, the query is the problem; open an issue with the tool name.

**`401 Unauthorized`** — the client is not sending `Authorization: Bearer …`, or `AUTH_TOKEN` differs between server and client. `/health` is exempt from auth, so a working `/health` and a failing `/mcp` points here.

**`401` after a successful Cloudflare Access login**: `CF_ACCESS_TEAM_DOMAIN` or `CF_ACCESS_AUD` is not set on the server, or the AUD tag belongs to another Access application. The server log shows `Rejected Cloudflare Access assertion: …` when the assertion fails verification.

**`show_*` tools return rows but no chart**: the client is connected through the Cloudflare MCP Server Portal, which rewrites `ui://` URIs. Use the direct Access connection above. Clients without MCP Apps support always get plain rows.
