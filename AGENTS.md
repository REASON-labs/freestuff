# freestuff — Give-it-away board

## What this is
Tiny self-hosted board for giving things away to friends. Public browse + claim (with waitlist), admin add/edit/delete, claim management.

## Stack
- **Flask 3.x** (Python 3.12) — single-file app (`app.py`, 1076 lines)
- **SQLite** — data stored in `data/freestuff.db`
- **Pillow** + **pillow-heif** — image upload with HEIC→JPEG conversion
- **Gunicorn** — production serving
- **Docker** deployment
- **hardening.py** — rate limiting module

## Key features
- Items: browse available, claim (or join waitlist)
- Admin: add/edit/delete items, see queue, mark given away, remove claims
- Rate limiting: claim_burst (3/2min), claim_sustained (10/hr), claim_item (2/hr/item), login_failed (5/15min)
- Image upload: PNG/JPG/GIF/WEBP direct, HEIC/HEIF converted to JPEG
- Anti-abuse: rate limiter, disposable email blocking (optional), max 50MP image guard
- Authentication: ADMIN_PASSWORD_HASH (preferred) or ADMIN_PASSWORD fallback
- Timezone-aware pickup dates (default empty = server TZ)
- Proxy-aware: TRUSTED_PROXIES for X-Forwarded-For (Traefik/nginx/Cloudflare)

## Config env vars
- `DATA_DIR` — data directory (default: `data/`)
- `SITE_NAME` / `SITE_TAGLINE` — site identity
- `ADMIN_PASSWORD_HASH` — werkzeug hash (preferred)
- `ADMIN_PASSWORD` — plaintext fallback
- `SECRET_KEY` — session security (auto-generated if missing)
- `MAX_UPLOAD_MB` — max upload size (default 8)
- `MAX_IMAGE_PIXELS` — decompression guard (default 50M)
- `TRUSTED_PROXIES` — reverse proxy count (default 0)
- `BLOCK_DISPOSABLE_EMAIL` — block throwaway emails (default off)
- `TIMEZONE` — timezone for pickup dates
- `SECURE_COOKIES` — HTTPS cookie flag

## Notes
- Single-file architecture — all routes, models, templates in one file
- Templates in `templates/`, static assets in `static/`
- Tests in `tests/`
- Sibling app to `rentstuff` (similar Flask pattern, different domain)

## Commands
- Install: `pip install -r requirements.txt -r requirements-dev.txt`
- Dev: `python3 app.py` (set `ADMIN_PASSWORD` first; serves on port 8000)
- Test: `python -m pytest`
- Docker: `docker compose up -d --build`
- Make an admin password hash: `python app.py hash-password`

## Key files
- `app.py` - config, routes, database access, uploads.
- `hardening.py` - rate limiter, signed form stamp, honeypot, input checks, JSON event log.
- `schema.sql` - SQLite schema, read by `app.py` at startup.
- `templates/`, `static/` - Jinja templates and CSS/JS.
- `tests/test_app.py` - the whole test suite.
- `Dockerfile`, `docker-compose.yml`, `.env.example` - container setup and the env var names.
- `.github/workflows/ci.yml` - runs pytest on Python 3.9, 3.11 and 3.12.

## Conventions
- From `CONTRIBUTING.md`: keep it a small, readable, single-file app; new features should earn their complexity.
- Add or update a test in `tests/test_app.py` for any behaviour change; `python -m pytest` must pass before a pull request.
- For anything larger than a small fix, open an issue first.
- CI also runs Python 3.9, so avoid syntax newer than that.

## Gotchas
- Never commit `.env` or `data/` (database and uploads); both are git-ignored.
- `docker-compose.yml` refuses to start without `ADMIN_PASSWORD` and `SECRET_KEY`, and passes only the variables it lists; add a line there for any other variable you set in `.env`.
- Rate-limit counters are in memory per Gunicorn worker, so raising the worker count loosens the limits (see `RATE_LIMITS` in `app.py`).
- The container runs as UID 10001; a `/data` volume made by an older image is owned by root and needs the one-time `chown` described in `Dockerfile`.
- Without `ADMIN_PASSWORD_HASH` or `ADMIN_PASSWORD` the app falls back to a default password; always set one.
