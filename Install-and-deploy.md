## First start

Signed-out visitors see a short page on what BOB does, how to start, and what it works with; it shows nothing from the studies on the server. A link to a study opens the sign-in dialog at once.

## Prebuilt image

If you received BOB as a Docker image file, load and run it without building:

```sh
docker load -i bob-image.tar
docker compose up --no-build
```

## API only

The same image works without the web interface, for scripts and other applications:

```sh
BOB_MODE=api docker compose up
```

Interactive API documentation is at http://localhost:8000/docs in either mode, and works offline; the raw description is at http://localhost:8000/openapi.json. Scripts authenticate with a personal API token (account menu, Account settings) sent as `Authorization: Bearer <token>`.

## On PostgreSQL

BOB uses SQLite by default. To run it on PostgreSQL instead, add the PostgreSQL override and choose a database password (letters and digits):

```sh
BOB_DB_PASSWORD=choose-a-password docker compose -f docker-compose.yml -f docker-compose.postgres.yml up -d
```

The database lives in the `bob-db` volume; raw files stay in `bob-data`.

## Start fresh

Data lives in the `bob-data` volume and survives rebuilds. To reset to the demo state:

```sh
docker compose down -v
docker compose up
```

## Network and security

The port is bound to this machine only (`127.0.0.1`). Anyone who can reach it can create an account, so do not expose it on a shared network without HTTPS and a reverse proxy. Sign-in allows 10 wrong passwords per account and 30 per client in 15 minutes, and sign-up 10 accounts per client per hour; behind a reverse proxy, set `FORWARDED_ALLOW_IPS` to the proxy's address so clients are told apart.

Safari asks "Allow downloads on this site?" the first time you export a file from BOB. Allow it once.

## Without Docker

```sh
python -m venv .venv
.venv/bin/pip install -r requirements.txt       # Windows: .venv\Scripts\pip
BOB_SEED_DEMO=1 .venv/bin/python -m bob
```

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `BOB_MODE` | `full` | `full` serves the web app and API; `api` serves the API only |
| `BOB_DATA_DIR` | `/data` in Docker | Database, raw files, and the session key |
| `DATABASE_URL` | SQLite in `BOB_DATA_DIR` | SQLite, or PostgreSQL as `postgresql+psycopg://user:password@host/database` |
| `BOB_BASE_IRI` | `http://localhost:8000` | Web address used to build BOB's IRIs in SBOL exports |
| `BOB_SEED_DEMO` | `1` in Compose | Creates the demo account on first start |
| `BOB_SECRET_KEY` | generated | Session signing key; generated once and kept in `BOB_DATA_DIR` |
| `BOB_SECURE_COOKIES` | `0` | Set to `1` behind HTTPS |
| `BOB_ALLOWED_HOSTS` | `localhost,127.0.0.1` | Host names BOB answers to; add your server's name when deploying (`*` allows any) |
| `BOB_ALLOW_SIGNUP` | `1` | Set to `0` to close self-service sign-up |
| `BOB_MAPPING_TIMEOUT_S` | `30` | Time limit for reading a file with a user-created mapping |
| `BOB_SYNBIOHUB_INSTANCES` | `https://synbiohub.org` | SynBioHub servers BOB may contact, comma-separated; BOB reaches no other host on a user's behalf |
| `BOB_CORS_ORIGINS` | `https://synbiosuite.org` | Web apps that may call BOB from the browser with an API token, comma-separated |
| `FORWARDED_ALLOW_IPS` | `127.0.0.1` | Proxy addresses whose forwarded client address is trusted (read by uvicorn) |
