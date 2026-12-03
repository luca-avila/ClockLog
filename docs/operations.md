# Operations runbook

Everything you do to ClockLog after the code is written: run it, migrate it, deploy it,
back it up, and diagnose it. One VPS, Docker Compose.

---

## Development

```bash
docker compose up -d              # backend + Postgres, migrations applied on boot
docker compose logs -f backend    # follow backend logs
cd frontend && npm run dev        # frontend on :3000, hot reload
```

`docker compose up` auto-loads `docker-compose.override.yml` (dev-only: `dev` stage,
`./backend` bind mount, local credentials, no prod sidecars), so the container
serves the checkout and Python edits reload without a rebuild. **Rebuild only when
`pyproject.toml` or the Dockerfile changes:**

```bash
docker compose up -d --build backend
```

The base `docker-compose.yml` is prod-safe and interpolates its required variables
from `.env` / the shell, so development also needs an env file. `cp .env.example
.env` works as-is: the override replaces the runtime values with local
clocklog/clocklog credentials and an empty runtime `RESEND_API_KEY`, so the
placeholders only have to exist for interpolation — including a non-secret
`RESEND_API_KEY` placeholder, which the base's `${RESEND_API_KEY:?}` requires but
the override empties at runtime. A missing required variable fails fast: `docker
compose config` exits non-zero with a `... required in .env` message.

Interpolation covers profile-excluded services too: `NEXT_PUBLIC_API_URL` must exist
in `.env` even though the frontend does not run in Compose in dev (it runs on the
host via `npm run dev`), and the `backup` sidecar only starts in prod. The GitHub
workflow injects the same values as job-level `env` because a runner has no `.env`.

Postgres is not published to the host — uncomment the `ports` block under `db` if you
need `psql` from outside.

### First run

Registration is open — sign up from the app at <http://localhost:3000>. An address must
be verified before it can sign in.

**In development no mail is sent.** The override leaves `RESEND_API_KEY` empty at
runtime in the container, so the sender writes the email content — including the
link — to the log instead:

```bash
docker compose logs backend | grep 'not sent, no RESEND_API_KEY'
```

Open that URL and you are verified and signed in. The same applies to password-reset
links. This is also how CI runs: no test may touch the network, and `conftest.py`
asserts the key is empty before the suite starts.

**Lost a password?** Use the app's own recovery flow — that is what it is for. The
manual override still exists for the case where mail delivery itself is broken:

```bash
docker compose exec backend python -c "
from app.core.security import get_password_hash; print(get_password_hash('new-password'))"
docker compose exec db psql -U clocklog -d clocklog \
  -c "UPDATE \"user\" SET hashed_password='<paste-hash>', password_changed_at=now() \
      WHERE email='you@example.com';"
```

Move `password_changed_at` in the same statement — it is what invalidates the account's
outstanding tokens. Skipping it leaves every old session valid, which defeats the point
if you are resetting because a token leaked.

**Verifying an address by hand**, if a provider is bouncing mail:

```bash
docker compose exec db psql -U clocklog -d clocklog \
  -c "UPDATE \"user\" SET email_verified_at=now() WHERE email='them@example.com';"
```

### Email delivery

Transactional mail goes through [Resend](https://resend.com) as a single authenticated
`httpx` POST — there is no SDK and no queue. Production needs three variables:

| Variable | Notes |
| --- | --- |
| `RESEND_API_KEY` | From the Resend dashboard. Required in `.env` (base `:?`); the dev/CI override empties it at runtime |
| `EMAIL_FROM` | Must be an address on a domain verified in Resend, e.g. `ClockLog <no-reply@example.com>` |
| `APP_BASE_URL` | Origin the links point at — the **frontend** origin, not the API |

Set up before the first real sign-up: verify the sending domain in Resend and publish
its SPF and DKIM records. Skipping this does not fail loudly — mail is simply delivered
to spam, and the symptom reaching you is "I never got the email".

Sends happen in a background task and failures are logged, never surfaced as a 500: a
registration that succeeded is not rolled back because a provider was slow. That makes
the log the only place a delivery problem shows up.

```bash
docker compose logs backend | grep -i 'email send failed'
```

The user-facing recovery for any lost mail is `resend-verification` or
`forgot-password` — both rate-limited per IP and per address.

---

## Migrations

**Always through Alembic. Never hand-written SQL against the database.**

```bash
docker compose exec backend alembic revision --autogenerate -m "add entry table"
docker compose exec backend alembic upgrade head
docker compose exec backend alembic downgrade -1     # roll back one
docker compose exec backend alembic current          # what is applied
docker compose exec backend alembic history          # the chain
```

**Review every autogenerated migration before committing it.** Autogenerate reliably
misses server defaults, index renames, and column type changes with data implications —
all three have bitten this repo. A PR that changes a model must include its migration.

The backend container runs `alembic upgrade head` before serving, in dev and in prod, so
deploys are unattended and a failed migration stops the boot rather than serving against
a stale schema.

---

## Tests and CI

```bash
./scripts/ci.sh                                       # everything CI runs
docker compose exec backend pytest                    # backend
docker compose exec backend pytest tests/timer/test_history.py
docker compose exec backend pytest -k aborted
cd frontend && npm run test                           # vitest
npx vitest run -t "round-trips an in-progress"     # one test by name
```

`.github/workflows/ci.yml` runs the same sequence on pushes and PRs to `main`: Compose
up, wait for the backend, then pytest, `ruff check`, `ruff format --check`, vitest,
eslint, `tsc --noEmit`.

### Test database safety

Backend tests `DELETE FROM` every table. They run against a **separate `clocklog_test`
database**, never the dev one. `TEST_DATABASE_URL` is set by `docker-compose.override.yml`;
if unset the backend derives it from `DATABASE_URL` by swapping in `clocklog_test`.

`tests/conftest.py` raises unless the resolved URL ends in `_test`. **That assertion is
the safety mechanism, not a formality — do not weaken it to make a test run.**

### Invariant tests

`test_independence.py` and `test_deletability.py` prove that `timer/` and `plan/` stay
mutually deletable. If one fails, the invariant broke: fix the code, not the test.

---

## Deployment

In the primary multi-project VPS setup, a central containerized **Caddy** reverse proxy
(`infra/caddy/`) handles HTTPS/TLS and routes traffic to ClockLog over an external
Docker network (`caddy-proxy`) via the `docker-compose.caddy.yml` overlay. Host-installed
`nginx` + `certbot` (`infra/nginx.example.conf`) remains supported as a standalone
fallback using `docker-compose.yml` alone.

Prod images are built in CI, not on the VPS. Every push to `main` triggers
`.github/workflows/publish.yml`, which compiles the prod stages and pushes them to
GHCR (`ghcr.io/luca-avila/clocklog-backend|frontend|backup`, tags `:latest` and
`:<sha>`). The VPS only pulls and restarts — no `npm ci`, no Next build, no `pip
install` on the small machine.

```bash
# First time: .env, registry login, shared proxy network, and pull
cp .env.example .env      # then fill in every value
docker login ghcr.io -u <tu-usuario> -p <PAT con read:packages>  # una vez; imagenes privadas
docker network create caddy-proxy   # once per VPS (if not created yet by central Caddy)
docker compose -f docker-compose.yml -f docker-compose.caddy.yml pull
docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d

# Subsequent deploys (segundos, no minutos)
git pull
docker compose -f docker-compose.yml -f docker-compose.caddy.yml pull
docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d
```

One-time GitHub setup: repo variable `NEXT_PUBLIC_API_URL =
https://clocklog.net/api` (Settings -> Secrets and variables -> Actions ->
Variables). The frontend build bakes it into the bundle, so `publish.yml` refuses
to build while the variable is empty rather than shipping a bundle that points
nowhere. No secret is needed for the push itself: the workflow uses the built-in
`GITHUB_TOKEN` with `packages: write`.

Pinned deploy and rollback via `TAG` (defaults to `latest`):

```bash
TAG=<sha> docker compose -f docker-compose.yml -f docker-compose.caddy.yml pull
TAG=<sha> docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d
```

A rollback is the same with the previous sha — no rebuild, just a pull. `up -d
--build` still works as an emergency fallback (the `build:` blocks stay in the
compose file), but it is no longer the deploy path.

`docker-compose.yml` is the full prod stack: backend (prod stage, non-root),
Postgres, frontend and the backup sidecar, with `restart: unless-stopped`, capped
JSON-file logging (10 MB × 3), loopback-only ports and `${VAR:?}` fail-fast for
**every** required variable — `RESEND_API_KEY` included. Layering
`-f docker-compose.yml -f docker-compose.caddy.yml` attaches `frontend` and
`backend` to `caddy-proxy` with explicit aliases (`clocklog-frontend`,
`clocklog-backend`) while keeping `db` and `backup` isolated on `default`. Passing
explicit `-f` flags means Compose does **not** auto-load `docker-compose.override.yml`,
so prod is clean by construction rather than by undoing dev values.

### Verifying the fail-fast and a prod boot

The `:?` gates are reproducible without relying on the checkout's `.env`. To prove
each one, point Compose at an env file that has every required variable except the
one under test:

```bash
cp .env.example /tmp/prod-env-complete
sed -i 's/^RESEND_API_KEY=.*/RESEND_API_KEY=test-only-not-a-real-key/' /tmp/prod-env-complete
for v in SECRET_KEY DATABASE_URL CORS_ORIGINS EMAIL_FROM APP_BASE_URL \
         POSTGRES_USER POSTGRES_PASSWORD POSTGRES_DB NEXT_PUBLIC_API_URL \
         RESEND_API_KEY; do
  grep -v "^$v=" /tmp/prod-env-complete > "/tmp/prod-env-without-$v"
  docker compose -f docker-compose.yml --env-file "/tmp/prod-env-without-$v" \
    config >/dev/null 2>&1 \
    && echo "FAIL: $v not required" || echo "ok: $v required"
done
```

Smoke-boot prod in a throwaway project before a real deploy (it builds the prod-stage
images and starts all four services on loopback ports):

```bash
docker compose -f docker-compose.yml \
  --env-file /tmp/prod-env-complete -p clocklog-prodcheck up -d --build
curl -fsS http://localhost:8000/health
docker compose -p clocklog-prodcheck ps
docker compose -p clocklog-prodcheck down -v
```

### Generating the secret

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Rotating `SECRET_KEY` invalidates every issued token on every account — everyone signs
in again. It is the blunt instrument; revoking one account's sessions is a password
change, which moves `password_changed_at`.

### Environment variables

| Variable | Service | Notes |
| --- | --- | --- |
| `DATABASE_URL` | backend | `postgresql+asyncpg://…` |
| `SECRET_KEY` | backend | JWT signing key; generate as above |
| `CORS_ORIGINS` | backend | Comma-separated allowlist. Credentials are off, so this is an explicit allow |
| `LOGIN_RATE_LIMIT` / `LOGIN_RATE_WINDOW_SECONDS` | backend | Per-IP sliding window on the credential endpoints (defaults 10 / 60) |
| `AUTH_EMAIL_RATE_LIMIT` / `AUTH_EMAIL_RATE_WINDOW_SECONDS` | backend | Tighter window on endpoints that send mail, keyed per IP **and** per address (defaults 3 / 3600) |
| `RESEND_API_KEY` | backend | Required (`:?` in the base). In dev/CI the runtime value is empty (override), which disables sending and logs the link instead |
| `EMAIL_FROM` | backend | Verified sender address |
| `APP_BASE_URL` | backend | Frontend origin the emailed links point at |
| `TEST_DATABASE_URL` | backend (dev/CI) | Must end in `_test` |
| `NEXT_PUBLIC_API_URL` | frontend | **Baked in at build time** |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | db | |
| `BACKUP_INTERVAL_SECONDS` / `BACKUP_KEEP` / `BACKUP_RCLONE_REMOTE` | backup | Dump cadence, local copies kept, optional off-site remote |

**`NEXT_PUBLIC_API_URL` is compiled into the client bundle.** Changing it requires
rebuilding the frontend image — restarting the container does nothing.

### Images

- `backend/Dockerfile` is multi-stage: `dev` (adds pytest, ruff, httpx) and `prod`
  (runtime deps only, non-root `appuser`). The base `docker-compose.yml` targets
  `prod`; `docker-compose.override.yml` switches it to `dev` for local work.
- `frontend/Dockerfile` builds a Next.js standalone server on `node:20-alpine`.
- Prod images live in GHCR (`ghcr.io/luca-avila/clocklog-*`, private) and are
  published by `.github/workflows/publish.yml` on every push to `main` (`:latest`
  plus `:<sha>`, `linux/amd64`, BuildKit `gha` cache). The compose file keeps its
  `build:` blocks so a smoke-boot (`-p clocklog-prodcheck up -d --build`) and an
  emergency local build still work, but the deploy path is `pull` + `up -d`.

### Required variables and fail-fast

The base file requires `SECRET_KEY`, `DATABASE_URL`, `CORS_ORIGINS`, `EMAIL_FROM`,
`APP_BASE_URL`, `POSTGRES_USER`/`POSTGRES_PASSWORD`/`POSTGRES_DB`,
`NEXT_PUBLIC_API_URL` and `RESEND_API_KEY`. While one is missing or empty,
`docker compose -f docker-compose.yml config` exits non-zero naming the variable —
the stack will not boot half-configured, in dev or in prod.

`RESEND_API_KEY` looks like a contradiction ("empty in dev/CI" vs "required") and
isn't: Compose interpolates each file's `${VAR:?}` *before* the override merges, so
an override cannot rescue a `:?` from the base — the base must require the key in
every mode. Dev and CI therefore satisfy the *interpolation* with a non-secret
placeholder (`.env` locally, step-level `env` in CI), and
`docker-compose.override.yml` pins the *runtime* value to empty, which is what the
container sees: the sender logs the verification/reset link and `tests/conftest.py`
keeps asserting an empty runtime key. Prod uses the real key. Leaving it empty in
the prod `.env` fails `config` with `RESEND_API_KEY required in .env`; leaving the
placeholder boots but Resend rejects every send at runtime (auth error in the
logs) — replace it, like `SECRET_KEY`.

### Reverse proxy (Caddy)

The primary production setup fronts ClockLog (and any other projects on the same VPS)
with a central containerized **Caddy** stack (`infra/caddy/`), connected over a shared
external Docker network (`caddy-proxy`). Reference files live at:

- `infra/caddy/docker-compose.example.yml` — standalone `caddy:2-alpine` service
  publishing `80`, `443`, and `443/udp`, with persistent bind mounts `./caddy-data:/data`
  (ACME certs & state) and `./caddy-config:/config`.
- `infra/caddy/Caddyfile.example` — single-origin routing (`www` → apex redirect,
  `handle_path /api/*` → `clocklog-backend:8000`, `handle` → `clocklog-frontend:3000`).
- `docker-compose.caddy.yml` — overlay that attaches `frontend` (`clocklog-frontend`)
  and `backend` (`clocklog-backend`) to `caddy-proxy` while keeping `db` and `backup`
  exclusively on ClockLog's internal `default` network.

One-time VPS setup for the central Caddy stack (in its own directory, e.g.
`/opt/caddy`):

```bash
docker network create caddy-proxy
mkdir -p /opt/caddy
cp infra/caddy/docker-compose.example.yml /opt/caddy/docker-compose.yml
cp infra/caddy/Caddyfile.example /opt/caddy/Caddyfile
cd /opt/caddy && docker compose up -d
```

Keep `/opt/caddy/caddy-data` persistent across container recreations so Let's Encrypt
certificates are not re-issued repeatedly. When adding another VPS app or updating
routes, edit `/opt/caddy/Caddyfile` and reload without downtime:

```bash
docker compose -f /opt/caddy/docker-compose.yml exec caddy \
  caddy reload --config /etc/caddy/Caddyfile
```

**Loopback `ports` compatibility:** `docker-compose.caddy.yml` intentionally leaves
`127.0.0.1:8000` and `127.0.0.1:3001` from `docker-compose.yml` intact so all Compose
v2 versions work and `curl -fsS http://localhost:8000/health` checks keep working. If
another VPS project ever collides on `:8000` or `:3001`, clear `ports` in a local
override file (e.g. `ports: !reset []` on Compose ≥ 2.24.4).

#### Cutover from host nginx + certbot (and rollback)

1. Ensure the shared network exists (`docker network create caddy-proxy`) and validate the
   merged config (`docker compose -f docker-compose.yml -f docker-compose.caddy.yml config`)
   plus your `/opt/caddy/Caddyfile`.
2. Recreate ClockLog with the Caddy overlay (loopback ports stay up, so nginx keeps
   serving until stopped):
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d
   ```
3. Stop host `nginx` (do **not** uninstall it yet) to free ports `80` and `443`:
   ```bash
   sudo systemctl stop nginx
   ```
4. Start the central Caddy stack (`cd /opt/caddy && docker compose up -d`), wait for
   automatic TLS certificate issuance, and verify `https://clocklog.net` and
   `https://clocklog.net/api/health`. Disable host `nginx` / `certbot.timer` only after
   confirming HTTPS works.
5. **Rollback:** stop Caddy (`cd /opt/caddy && docker compose down`) and start host
   `nginx` (`sudo systemctl start nginx`). `docker-compose.yml` and
   `infra/nginx.example.conf` stay untouched for instant fallback.

#### `X-Forwarded-For` and client IPs

`client_ip()` in `backend/app/core/ratelimit.py` takes the **last non-empty** entry of
`X-Forwarded-For` (falling back to `request.client.host` if missing or blank):

- **Caddy** overwrites `X-Forwarded-For` with the socket peer IP by default, and appends
  only when `trusted_proxies` is explicitly configured.
- **nginx** appends the socket peer via `$proxy_add_x_forwarded_for`, so earlier entries
  are client-controlled and rotating them must not buy a fresh rate-limit bucket.

If an extra proxy or CDN (e.g. Cloudflare) is ever placed in front of Caddy, configure
Caddy's `trusted_proxies` (or overwrite at the edge) so rate limits see real client
IPs rather than the upstream proxy IP.

#### Host nginx fallback

A worked host-nginx example still lives at `infra/nginx.example.conf` (fronting
`127.0.0.1:3001` for `/` and `127.0.0.1:8000` for `/api/`, deployed with
`docker-compose.yml` alone).

---

## Backups

The `backup` sidecar (defined in the base compose file, running in prod) loops:
`pg_dump -Fc` into the `backups` volume every `BACKUP_INTERVAL_SECONDS` (default 24 h),
keeps `BACKUP_KEEP` local copies (default 14), and — when `BACKUP_RCLONE_REMOTE` is
set — copies each dump off-site with rclone. An upload failure logs a warning and
keeps the local copy; it never stops the loop. Rotation runs regardless of upload
outcome.

The compose defaults only apply while the variable is absent from `.env`. A real
`.env` that sets `BACKUP_KEEP=2` wins over the default, so check (and raise, if
needed) the value in the production `.env` — editing the compose default alone does
not change retention on a host that already sets the variable.

For an off-site remote, mount `rclone.conf` read-only into the container (the line is
already in `docker-compose.yml`, commented). Leaving `BACKUP_RCLONE_REMOTE` empty is a
conscious local-only choice: verify periodically and test a restore.

### Check that backups are actually happening

```bash
docker compose -f docker-compose.yml logs backup | tail -20
docker compose -f docker-compose.yml exec backup ls -lh /backups
```

A backup you have never restored is a hypothesis. Test it.

### Restore

```bash
# 1. Stop the backend so nothing writes mid-restore
docker compose -f docker-compose.yml stop backend

# 2. Restore into the existing database (custom format, --clean drops first)
docker compose -f docker-compose.yml exec backup \
  sh -c 'pg_restore --clean --if-exists -d "$PGDATABASE" /backups/clocklog-<stamp>.dump'

# 3. Bring the backend back (it will run `alembic upgrade head` on boot)
docker compose -f docker-compose.yml start backend
```

If the dump predates a migration, step 3 brings the schema forward. If it *postdates*
the running code, roll the code forward first — never downgrade a schema to fit a dump.

---

## Monitoring and diagnosis

Every response carries `X-Request-ID`. Every unhandled exception logs exactly one JSON
line containing that id, the method, the path, the error, and the traceback. The client
gets `{"code": "INTERNAL_ERROR", "message": "Internal server error", "request_id": …}`
and never a traceback.

```bash
docker compose logs backend | grep <request-id>
docker compose logs backend | grep unhandled_exception
```

Liveness: `curl -fsS http://localhost:8000/health`.

### Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| `pytest` errors with `TEST_DATABASE_URL must point at a *_test database` | The resolved URL does not end in `_test`. Fix the env var — never the assertion. |
| Backend won't start, Alembic errors on boot | A migration failed. `docker compose logs backend`, then `alembic current` / `alembic history`. |
| Frontend fetches fail with a CORS error | `CORS_ORIGINS` does not list the browser's origin. Dev default is `http://localhost:3000`. |
| Frontend still calls the old API host | `NEXT_PUBLIC_API_URL` is baked in at build time — rebuild the frontend image. |
| Backend code changes have no effect | The bind mount covers `.py` files, so this usually means a dependency or Dockerfile change: `docker compose up -d --build backend`. |
| `docker compose config` fails with `... required in .env` | A required variable is missing from `.env` (or the shell). Fill it in; in dev, `cp .env.example .env` provides placeholders the override then replaces at runtime. |
| `./backend:/app` or `target: dev` shows up in a prod compose config | The dev override was auto-loaded — the command must pass an explicit `-f`, e.g. `docker compose -f docker-compose.yml config`. |
| `docker compose config` fails with `RESEND_API_KEY required in .env` | The `.env` (or shell) carries a missing/empty key — e.g. an `.env` copied from a pre-handoff `.env.example`. Set the non-secret placeholder (dev) or the real key (prod); `cp .env.example .env` restores the placeholder. |
| Prod boots but verification/reset emails are only logged | The dev override was auto-loaded: the deploy command omitted `-f`, so the override emptied `RESEND_API_KEY` at runtime. Deploy with `docker compose -f docker-compose.yml up -d --build` — an explicit `-f` never loads the override. |
| Prod boots but Resend rejects sends with an auth error | The `.env` still has the non-secret placeholder instead of a real key. Replace it and redeploy — like `SECRET_KEY`, the placeholder passes interpolation but fails in production. |
| Backups keep fewer copies than the compose default | The production `.env` sets `BACKUP_KEEP` (e.g. `2`), which overrides the compose default. Raise it in `.env`. |
| Async test hangs or raises "attached to a different loop" | asyncpg binds a connection to its creating loop. Keep the session-scoped loop settings in `pyproject.toml`. |
| A 500 with no detail | Grep the logs for the `X-Request-ID` from the response. |
| `network caddy-proxy declared as external, but could not be found` | Create the shared proxy network once on the VPS: `docker network create caddy-proxy`. |
| Caddy returns `502` on `clocklog-frontend` or `clocklog-backend` | ClockLog was started without `docker-compose.caddy.yml` (or another container did not join `caddy-proxy`). Deploy with `-f docker-compose.yml -f docker-compose.caddy.yml`. |
| `429` on every login attempt | The sliding window is per IP and in memory; wait out `Retry-After`, or restart the backend to clear it. If behind an extra proxy/CDN in front of Caddy, configure `trusted_proxies` so `X-Forwarded-For` carries the client IP. |
| ESLint fails with `no-restricted-imports` | A timer↔plan (or shared→feature) import crept in. Move the shared piece into `shared/`. |
| `test_plan_contains_no_timer_vocabulary` fails on a file you only added a header to | The standard license header contains "Pomodoro". Use the `plan/` variant — see AGENTS.md § License headers. |
| Timer under-reports elapsed time in a background tab | A counter is accumulating instead of deriving from `startedAt`. Fix at the engine, not the component. |
| "N blocks could not be saved" toast | The offline queue dropped payloads the server rejected with a 4xx. Check the backend logs for the rejection reason — this is real data loss, not a cosmetic warning. |
| Blocks stop syncing but the timer runs fine | By design: saves are queued write-behind. Check `localStorage.clocklog_block_queue` and whether the session expired (401 pauses the flush). |

---

## Routine maintenance

- **Dependencies:** none are added without asking. When bumping, run `./scripts/ci.sh`
  before committing.
- **Disk:** `docker system prune` after repeated rebuilds; the `backups` volume is
  self-rotating.
- **Logs:** capped at 10 MB × 3 per service by the compose file's logging block.
- **Certificates:** managed automatically by Caddy inside `./caddy-data` (or, on the
  host-nginx fallback, by certbot — verify with `certbot renew --dry-run`).
- **Disk growth is now other people's data.** Accounts are unmetered by decision (G-6),
  so blocks and entries accumulate at a rate you do not control. Watch the volume rather
  than assume it; the same goes for the `backups` volume, whose dumps now contain
  third-party records and should be treated accordingly wherever they are copied.
- **Email reputation:** if sign-ups stop completing, check Resend's dashboard for
  bounces and complaints before looking at the app.
