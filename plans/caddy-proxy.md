# Plan: Caddy Reverse Proxy (Option B — Central Caddy + Compose Overlay)

## Goal

Enable ClockLog to run behind a central containerized Caddy reverse proxy shared across multiple VPS projects via an intuitive Docker Compose overlay (`docker-compose.caddy.yml`), self-explanatory host/network names (`caddy-proxy`, `caddy-data`, `caddy-config`, `clocklog-frontend`, `clocklog-backend`), and documented `X-Forwarded-For` compatibility—without breaking local development (`docker compose up`), CI (`.github/workflows/ci.yml`), or existing standalone `docker-compose.yml` deployments.

## Out of scope

- Removing or breaking `docker-compose.yml`, `docker-compose.override.yml`, or `infra/nginx.example.conf` (the existing nginx setup remains valid as a fallback and historical references in `docs/next-static-export-migration.md` and `docs/decisions/006-open-registration.md` stay untouched).
- Modifying application business logic, database schema, Alembic migrations, frontend code, or `.github/workflows/ci.yml` / `.github/workflows/publish.yml`.
- Managing or provisioning other VPS projects' compose files or running live VPS cutover commands from this repository.
- Adding new Python or Node dependencies.

## Decisions & Deviations

Deviations from existing design/specs:
- **Deployment topology in docs (`README.md`, `AGENTS.md`, `docs/operations.md`, `docs/architecture.md`)**: Existing docs describe host-installed `nginx` + `certbot` fronting `127.0.0.1:3001` and `127.0.0.1:8000`. This plan introduces a central containerized **Caddy** reverse proxy stack (`infra/caddy/`) connected over an external Docker network (`caddy-proxy`) via a Compose overlay (`docker-compose.caddy.yml`) as the primary documented multi-project VPS setup, while preserving single-origin routing (`/api/*` stripped to `/`, `/` to frontend, `www` → apex redirect) and keeping `docker-compose.yml` loopback ports intact for compatibility.
- **Keep host loopback `ports` on `docker-compose.yml` in the overlay**: Rather than stripping `ports` with Compose `!reset []` (which requires Compose ≥ 2.24.4 and could fail on older VPS `docker-compose-plugin` versions), `docker-compose.caddy.yml` leaves the `127.0.0.1:8000` / `127.0.0.1:3001` bindings untouched so all Compose v2 versions work and `curl -fsS http://localhost:8000/health` smoke checks still succeed; `docs/operations.md` notes how to override/clear loopback ports if another VPS project ever collides on `:8000` or `:3001`.
- **Intuitive naming across VPS boundaries**:
  - Shared external Docker network: `caddy-proxy` (explicit `name: caddy-proxy` so Compose never directory-prefixes it).
  - ClockLog service network aliases on `caddy-proxy`: `clocklog-frontend` (port `3000`) and `clocklog-backend` (port `8000`), preventing DNS collisions with generic `frontend`/`backend` services from other projects.
  - Host-mounted Caddy directories in `infra/caddy/docker-compose.example.yml`: `./caddy-data:/data` and `./caddy-config:/config` (instead of generic `./data` / `./config`), plus `./Caddyfile:/etc/caddy/Caddyfile:ro`.

## Interface

1. **ClockLog Compose overlay (`docker-compose.caddy.yml`)**:
   - Layered on top of `docker-compose.yml` in prod:
     `docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d`
   - Attaches `frontend` to `default` and `caddy-proxy` (alias `clocklog-frontend`).
   - Attaches `backend` to `default` and `caddy-proxy` (alias `clocklog-backend`).
   - Keeps `db` and `backup` strictly on `default` (never connected to `caddy-proxy`).
   - Declares `networks.caddy-proxy` with `external: true` and `name: caddy-proxy`, and `networks.default` explicitly.
   - Includes the standard AGPL-3.0 header.

2. **Central Caddy reference stack (`infra/caddy/docker-compose.example.yml` & `infra/caddy/Caddyfile.example`)**:
   - `infra/caddy/docker-compose.example.yml`: standalone `caddy:2-alpine` service publishing `80:80`, `443:443`, `443:443/udp`, mounting `./Caddyfile:/etc/caddy/Caddyfile:ro`, `./caddy-data:/data`, `./caddy-config:/config`, capped `json-file` logging (`10m` × `3`), attached to `caddy-proxy` (`external: true, name: caddy-proxy`).
   - `infra/caddy/Caddyfile.example`:
     - `www.clocklog.net` → `redir https://clocklog.net{uri} permanent`
     - `clocklog.net`:
       - `handle_path /api/*` → `reverse_proxy clocklog-backend:8000` (strips `/api` prefix so `/api/auth/register` reaches FastAPI as `/auth/register`)
       - `handle` → `reverse_proxy clocklog-frontend:3000`
     - Annotated multi-project snippet showing how another VPS app joins `caddy-proxy` with its own alias and adds a site block.
   - Both files carry the standard AGPL-3.0 header.

3. **Proxy IP extraction (`backend/app/core/ratelimit.py` → `client_ip(request)`)**:
   - Signature unchanged: `client_ip(request) -> str`.
   - Continues extracting the last entry of `X-Forwarded-For` (compatible with Caddy's default single-IP `X-Forwarded-For` overwrite, Caddy with `trusted_proxies` appending, and nginx's `$proxy_add_x_forwarded_for`), hardened to select the last **non-empty** comma-separated segment and fall back to `request.client.host` (or `"unknown"`) if `X-Forwarded-For` contains only whitespace/commas.
   - Docstring updated to document reverse-proxy (`Caddy` / `nginx`) `X-Forwarded-For` semantics accurately.

## Behaviors to test

- **Overlay Compose validation & network isolation**:
  - `docker compose -f docker-compose.yml -f docker-compose.caddy.yml config` succeeds (given complete `.env` / test env) and shows:
    - `frontend` on `default` + `caddy-proxy` with alias `clocklog-frontend`.
    - `backend` on `default` + `caddy-proxy` with alias `clocklog-backend`.
    - `db` and `backup` on `default` only (absent from `caddy-proxy`).
    - `caddy-proxy` configured as `external: true` with exact name `caddy-proxy`.
  - `docker compose config` (default dev composition) and `docker compose -f docker-compose.yml config` (base prod composition) continue succeeding with no dependency on `caddy-proxy`.
- **Caddy central stack validation**:
  - `docker compose -f infra/caddy/docker-compose.example.yml config` validates cleanly and maps `./caddy-data:/data`, `./caddy-config:/config`, `./Caddyfile:/etc/caddy/Caddyfile:ro`, and external network `caddy-proxy`.
  - `caddy validate` (if `caddy` container is run ephemerally in scratch validation) accepts `infra/caddy/Caddyfile.example`.
- **Rate-limiter `client_ip` behavior (`backend/tests/test_rate_limit.py`)**:
  - Single-IP `X-Forwarded-For` emitted by Caddy (`"203.0.113.10"`) scopes rate limits to `"203.0.113.10"`.
  - Multi-hop / spoofed prefix `X-Forwarded-For` (`"9.9.9.9, 1.1.1.1"`) still resolves to the last proxy-vouched hop (`"1.1.1.1"`).
  - Malformed whitespace-only or trailing-comma `X-Forwarded-For` (`"   "`, `"1.1.1.1, "`) does not return `""`; resolves to `"1.1.1.1"` for `"1.1.1.1, "` and falls back to `request.client.host` (or `"unknown"`) for `"   "` / `","`.
- **Full repository regression**:
  - `./scripts/ci.sh` (pytest including `test_independence.py` and `test_deletability.py`, `ruff check .`, `ruff format --check app tests`, `vitest`, `eslint`, `tsc --noEmit`) passes.

## Steps

1. **Add ClockLog Caddy overlay (`docker-compose.caddy.yml`)**:
   - Create `docker-compose.caddy.yml` with AGPL-3.0 header, attaching `frontend` (`clocklog-frontend`) and `backend` (`clocklog-backend`) to external `caddy-proxy` alongside `default`, keeping `db` and `backup` on `default` only.
2. **Add central Caddy reference config (`infra/caddy/`)**:
   - Create `infra/caddy/docker-compose.example.yml` using `caddy:2-alpine`, `./caddy-data:/data`, `./caddy-config:/config`, `./Caddyfile:/etc/caddy/Caddyfile:ro`, ports `80`/`443`/`443/udp`, and external network `caddy-proxy`.
   - Create `infra/caddy/Caddyfile.example` with `www` → apex redirect, `handle_path /api/*` → `clocklog-backend:8000`, `handle` → `clocklog-frontend:3000`, and multi-project comments.
3. **Harden and document `client_ip` in `backend/app/core/ratelimit.py` + tests**:
   - Update `client_ip()` to ignore empty trailing segments in `X-Forwarded-For` and update its docstring for Caddy + nginx.
   - Add unit test coverage in `backend/tests/test_rate_limit.py` for single-IP Caddy headers, trailing-comma, and whitespace-only headers.
4. **Update operational documentation**:
   - Update `docs/operations.md` (Deployment, Reverse Proxy / Caddy section, Routine maintenance, Troubleshooting) with:
     - One-time VPS setup (`docker network create caddy-proxy`, central Caddy stack using `caddy-data` / `caddy-config`, `Caddyfile`).
     - ClockLog prod deploy/update/rollback commands using `-f docker-compose.yml -f docker-compose.caddy.yml`.
     - Safe cutover & rollback steps from host `nginx` + `certbot` to Caddy, plus note on `ports` collision handling if needed.
     - Updated `X-Forwarded-For` explanation covering Caddy and nginx.
   - Update concise stack/proxy references in `README.md`, `AGENTS.md`, `docs/architecture.md`, and `backend/app/core/config.py` comment where they still mention nginx/certbot as the sole setup.
5. **Verify configs and run CI checks**:
   - Validate `docker compose config` combinations (`dev`, base prod, base+caddy overlay, and `infra/caddy/docker-compose.example.yml`).
   - Run `./scripts/ci.sh` and confirm clean `git status`.

## Doors

- **`one-way (execution-time)`**: None. Implementing and testing these files locally touches only the local workspace and `clocklog_test` (no live VPS, DNS, ACME/Let's Encrypt servers, or production database are touched).
- **`one-way (merge-time)`**:
  - **Live VPS reverse-proxy cutover & ACME certificate state (`./caddy-data:/data`)**: Once merged and executed on the VPS, stopping host `nginx` and starting Caddy on `80`/`443` switches live TLS termination for `clocklog.net`. Losing `./caddy-data` across container recreations triggers repeated Let's Encrypt issuance and risks ACME rate limits. Blast radius is shrunk by bind-mounting `./caddy-data:/data` explicitly, keeping `nginx` stopped (not uninstalled) until Caddy serves valid HTTPS, and validating `Caddyfile` + `docker compose ... config` before cutover. Human must verify `./caddy-data` permissions/persistence and that `docker network create caddy-proxy` exists on the VPS before running `up -d`.
  - **Shared external network exposure (`caddy-proxy`)**: Connecting `frontend` and `backend` to `caddy-proxy` places them on a network shared with Caddy and other VPS projects. Blast radius is shrunk by using explicit service aliases (`clocklog-frontend`, `clocklog-backend`) to prevent DNS collisions and keeping `db` and `backup` exclusively on ClockLog's internal `default` network. Human must inspect `docker-compose.caddy.yml` to verify `db` and `backup` have no `caddy-proxy` attachment.
  - **Rate-limiter IP resolution (`backend/app/core/ratelimit.py`)**: Changes how auth rate limits identify client IPs in production. Blast radius is shrunk by preserving last-entry semantics, keeping the function pure/small, and verifying all cases in `backend/tests/test_rate_limit.py`. Human must verify Caddy is not fronted by an unconfigured extra proxy (or configures `trusted_proxies` if Cloudflare/CDN is ever added).
- **`two-way`**:
  - Adding `docker-compose.caddy.yml`, `infra/caddy/docker-compose.example.yml`, `infra/caddy/Caddyfile.example`, documentation updates (`docs/operations.md`, `README.md`, `AGENTS.md`, `docs/architecture.md`), and tests in `backend/tests/test_rate_limit.py`. All cleanly reversible with `git revert`, and keeping `docker-compose.yml` and `infra/nginx.example.conf` intact preserves instant rollback to host nginx.
