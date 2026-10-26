# Configuration

All settings are read from environment variables. A `.env` file in the working directory is picked up automatically. Only `DATABASE_URL` is required.

| Variable | Default | Notes |
|---|---|---|
| `DATABASE_URL` | _required_ | `postgresql://user:pass@host:5432/teslamate` |
| `AUTH_TOKEN` | _empty_ | Enables bearer auth on the HTTP endpoint. Generate one with `teslamate-mcp gen-token` |
| `CF_ACCESS_TEAM_DOMAIN` | _empty_ | Cloudflare Access team domain, e.g. `myteam.cloudflareaccess.com`. With `CF_ACCESS_AUD`, the HTTP endpoint also accepts requests carrying a verified `Cf-Access-Jwt-Assertion` |
| `CF_ACCESS_AUD` | _empty_ | Application Audience (AUD) tag of that Access application. Set both or neither |
| `HOST` | `0.0.0.0` | HTTP bind host |
| `PORT` | `8888` | HTTP bind port |
| `POOL_MIN_SIZE` | `1` | psycopg pool floor |
| `POOL_MAX_SIZE` | `10` | psycopg pool ceiling |
| `STATEMENT_TIMEOUT_MS` | `30000` | Connection-level `statement_timeout` bounding **every** query |
| `QUERY_TIMEOUT_MS` | `5000` | Tighter `statement_timeout` applied to `run_sql` specifically |
| `CUSTOM_SQL_ROW_LIMIT` | `1000` | Most rows `run_sql` returns, whatever `LIMIT` the query has |
| `REPORT_TIMEZONE` | `UTC` | IANA timezone for daily/weekly/monthly report buckets |
| `MAP_TILES` | `true` | Interactive basemap under the route, trip, places, and roads maps (CARTO tiles; Esri as fallback). `false` keeps the maps offline |
| `ENABLE_CHARGING_WRITES` | `false` | Registers `set_charging_cost` — see [Write Tools](Write-Tools) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | _empty_ | Enables OpenTelemetry export when set |
| `LOG_LEVEL` | `INFO` | Standard Python log level |
| `DEBUG` | `false` | Starlette debug mode — keep off in production |

## Notes on individual settings

### `DATABASE_URL`

Point this at the TeslaMate database. If TeslaMate runs in Docker with the database published on the host, the port is usually `5433` rather than `5432`, because the container maps `5433:5432`.

A read-only role is a good idea even though the server never writes on its default configuration:

```sql
CREATE ROLE teslamate_ro LOGIN PASSWORD '…';
GRANT CONNECT ON DATABASE teslamate TO teslamate_ro;
GRANT USAGE ON SCHEMA public TO teslamate_ro;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO teslamate_ro;
```

### `STATEMENT_TIMEOUT_MS` vs `QUERY_TIMEOUT_MS`

`STATEMENT_TIMEOUT_MS` is applied as a libpq connection option, so it bounds every query the server can issue — bundled reports included. It is a safety net against a pathological query pinning a PostgreSQL backend indefinitely.

`QUERY_TIMEOUT_MS` is the tighter bound `run_sql` sets inside its own read-only transaction, on the assumption that model-authored SQL deserves less rope than the queries shipped with the server.

If your `DATABASE_URL` already carries a libpq `options=` parameter, the server leaves it alone and `STATEMENT_TIMEOUT_MS` has no effect.

### `AUTH_TOKEN`

Only affects the HTTP transport; stdio inherits the trust of the process that launched it. When it is empty and Cloudflare Access is not configured either, the HTTP endpoint is unauthenticated and the server logs a warning at startup. Comparison is timing-safe.

`/health` is deliberately exempt from authentication so container health checks and external monitors can reach it.

### `CF_ACCESS_TEAM_DOMAIN` and `CF_ACCESS_AUD`

Set these when Cloudflare Access sits in front of the HTTP endpoint and clients should connect through it directly, for example claude.ai through an Access application with Managed OAuth. The server then also accepts requests carrying the `Cf-Access-Jwt-Assertion` header that Access adds, and verifies it: RS256 signature against the team's published keys (cached, and fetched again when the keys rotate), issuer, audience, and expiry.

`AUTH_TOKEN` keeps working alongside it; a request to `/mcp` needs one or the other. Set both variables or neither: one without the other fails at startup. [Deployment](Deployment) explains why this path matters for the charts.

### `REPORT_TIMEZONE`

Reports that bucket by day, week, or month use this to decide where midnight falls. The default of `UTC` means a drive at 01:30 local time may land in the previous day's bucket. Set it to your own IANA zone (`Europe/Istanbul`, `America/Los_Angeles`, …) and the buckets follow local midnight. Validated at startup — an unknown zone fails fast rather than erroring on the first query.

### `MAP_TILES`

The route, trip, places, and roads maps draw with MapLibre GL over CARTO's vector basemap (Positron or Dark Matter, matching the client). Where the client cannot run the interactive map (no WebGL, or blob workers blocked) or the basemap does not load, they fall back to a static map over Esri's gray canvas tiles from `server.arcgisonline.com`. The viewer's browser fetches the tiles, which reveals its IP address and the rough area being viewed to CARTO (or Esri). MapLibre itself is served by this server, not a CDN. Set `MAP_TILES=false` to keep the maps fully offline: the map library is not sent, and the maps still draw, without the basemap. The setting is part of each view's URI fingerprint, so toggling it never reuses a host's cached copy.

## Health endpoint

`GET /health` returns `200` with:

```json
{"status": "ok", "version": "0.17.0", "database": "ok"}
```

It runs a real `SELECT 1` against the pool. If the database is unreachable it returns `503` with `"status": "degraded"` and a `detail` field, which is what the Docker `HEALTHCHECK` keys off — a container that cannot reach PostgreSQL is reported unhealthy rather than looking fine while failing every call.
