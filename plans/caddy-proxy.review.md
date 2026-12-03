## Qué hace este cambio

Antes: ClockLog asumía `nginx` + `certbot` instalados en el host del VPS reenviando a puertos loopback (`127.0.0.1:8000` y `127.0.0.1:3001`), y `client_ip()` devolvía `""` si `X-Forwarded-For` traía una coma final o solo espacios, colapsando distintas IPs malformadas en un mismo bucket de rate limit.

Ahora: se agrega un overlay de Docker Compose para operar detrás de un Caddy centralizado en contenedor compartido entre proyectos del VPS (`caddy-proxy`), una pila de referencia para Caddy (`infra/caddy/`), documentación de despliegue/cutover/rollback, y tolerancia a segmentos vacíos al resolver la IP cliente desde `X-Forwarded-For`.

## Cómo funciona

1. En el VPS se crea una red Docker externa (`caddy-proxy`, con `name` explícito para que Compose no la prefije con el nombre del directorio) y se levanta el contenedor central de Caddy escuchando en `80`, `443` y `443/udp` (HTTP/3): `infra/caddy/docker-compose.example.yml`.
2. ClockLog se levanta combinando el Compose base con el overlay, lo que deja `db` y `backup` aislados en la red interna `default` y conecta solo `backend` y `frontend` a `caddy-proxy` con alias propios (`clocklog-backend`, `clocklog-frontend`) para evitar colisiones DNS con otros proyectos: `docker-compose.caddy.yml`.
3. Caddy redirige `www.clocklog.net` al apex, elimina el prefijo `/api` mediante `handle_path /api/*` antes de proxiar al backend (porque los routers de FastAPI montan en `/`) y envía el resto del tráfico al frontend: `infra/caddy/Caddyfile.example`.
4. Al llegar un request a `/auth/*`, el rate limiter (ventana deslizante en memoria por `ruta:ip`) recorre `X-Forwarded-For` de derecha a izquierda y toma el último segmento no vacío, que es el último salto agregado por el proxy (Caddy sobrescribe el header por defecto o agrega al final con `trusted_proxies`, y nginx agrega al final): `client_ip` (`backend/app/core/ratelimit.py`).
5. Si `X-Forwarded-For` falta o solo contiene comas/espacios, el bucle termina sin retorno y hace fallback al IP del socket (`request.client.host`, o `"unknown"` si no existe), evitando que entradas vacías compartan un bucket `""`: `client_ip` (`backend/app/core/ratelimit.py`).
6. La guía operativa documenta la instalación inicial de Caddy, el cutover sin desinstalar `nginx` hasta verificar HTTPS, el rollback inmediato y la recarga sin downtime (`caddy reload`): `docs/operations.md` (y referencias en `README.md`, `AGENTS.md`, `docs/architecture.md`, `backend/app/core/config.py`).

## Decisiones que tomó el código

- Mantener `127.0.0.1:8000` y `127.0.0.1:3001` en `docker-compose.yml` sin aplicar `ports: !reset []` en el overlay: funciona en cualquier versión de Docker Compose v2 y preserva healthchecks locales y rollback instantáneo a `nginx`, en lugar de exigir Compose ≥ 2.24.4.
- Nombrar los volúmenes bind del proxy `./caddy-data:/data` y `./caddy-config:/config` con rutas explícitas: evita confusiones al convivir con otros archivos del directorio central `/opt/caddy`, frente a nombres genéricos como `./data`.
- Mantener `request.headers.get("x-forwarded-for")` y confiar en el último salto no vacío en vez de implementar listas CIDR dentro de la app: la confianza de red permanece configurada en el proxy de borde.

## Qué prueban los tests

- Parsing unitario de `client_ip` con IP única de Caddy (`203.0.113.10`), múltiples saltos (`9.9.9.9, 1.1.1.1`), coma final (`1.1.1.1, `), headers vacíos/comas (`"   "`, `","`, `", , "`) y ausencia de `client`: `test_client_ip_takes_the_last_hop` (`backend/tests/test_rate_limit.py`).
- Rate limit HTTP real en `POST /auth/login`: bloqueo `429` por IP única de Caddy sin afectar otras IPs, bucket compartido entre `"198.51.100.2, "` y `"198.51.100.2"`, y fallback de `"   "` al socket host (`127.0.0.1`): `test_caddy_single_ip_and_trailing_comma_xff_rate_limiting` (`backend/tests/test_rate_limit.py`).
- Regresión completa con `./scripts/ci.sh` (176 tests backend incl. `test_independence.py` y `test_deletability.py`, `ruff`, 355 tests frontend Vitest, `eslint`, `tsc --noEmit`), validación de los 4 grafos de `docker compose config` y `caddy validate` sobre `Caddyfile.example`.
- Sin cubrir: el enrutamiento vivo entre contenedores Caddy ↔ `clocklog-backend`/`clocklog-frontend` y el handshake TLS/ACME en el VPS no corren en tests automatizados locales; se verifican en el cutover manual.

## Cómo probarlo a mano

1. En un VPS con DNS apuntando al host, crear la red y levantar Caddy desde su directorio (p. ej. `/opt/caddy`): `docker network create caddy-proxy`, copiar `infra/caddy/docker-compose.example.yml` a `docker-compose.yml` y `infra/caddy/Caddyfile.example` a `Caddyfile`, y ejecutar `docker compose up -d`.
2. Levantar ClockLog con `docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d` y verificar `https://clocklog.net`, `https://clocklog.net/api/health` y el redirect `www` → apex.
3. Inspeccionar `docker network inspect caddy-proxy` y confirmar que solo aparecen Caddy, `clocklog-frontend` y `clocklog-backend` (nunca `db` ni `backup`).

## Merge danger

- Door: **one-way en el despliegue sobre el VPS** (los cambios en git son reversibles con `git revert`, pero ejecutar el cutover detiene `nginx`, toma puertos `80`/`443` y emite certificados ACME reales sujetos a límites de tasa de Let's Encrypt).
- Blast radius: perder `./caddy-data` entre recreaciones fuerza re-emisiones ACME y puede agotar la cuota de Let's Encrypt; desplegar sin `docker-compose.caddy.yml` hace que Caddy devuelva `502` a todos los usuarios; conectar `db`/`backup` a `caddy-proxy` los expondría a otros proyectos del VPS; anteponer un CDN sin `trusted_proxies` hace que el rate limit bloquee la IP del CDN para todos.
- Look closely at:
  - `docker-compose.caddy.yml`: verificar que solo `backend` y `frontend` se unen a `caddy-proxy` con alias propios y que `db` y `backup` quedan exclusivamente en `default`.
  - `infra/caddy/docker-compose.example.yml`: verificar el bind mount persistente `./caddy-data:/data` antes de levantar Caddy en producción.
  - `infra/caddy/Caddyfile.example`: verificar `handle_path /api/*` → `clocklog-backend:8000` y la redirección `www` → apex.
  - `client_ip` (`backend/app/core/ratelimit.py`): verificar selección del último segmento no vacío y fallback a `request.client.host`.
- Open questions: ninguno. Si en el futuro otro proyecto del VPS colisiona con `127.0.0.1:8000` o `:3001`, puede añadirse un override local con `ports: !reset []` (Compose ≥ 2.24.4).
