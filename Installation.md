# Installation

Session Annotator is distributed as a Docker Compose application. The Compose stack includes the web app and a separate Speaches speech recognition service. You can start the app alone for text-only or browser speech use, or start both containers to enable private self-hosted recognition. The same Compose file supports a local Docker host and a Git-backed Portainer Stack.

## Docker Compose

1. Clone the project and copy `.env.example` to `.env`.
2. Set `APP_PASSWORD` to a unique password of at least 12 characters and `APP_SECRET` to a random secret of at least 32 characters.
3. Set `DATA_PATH` to the persistent host directory for uploaded recordings and transcripts. The default `./data` is suitable for a local installation.
4. Start the web app and Speaches service with `docker compose up --build -d`. To run without the self-hosted service, use `docker compose up --build -d annotator`.
5. Open `http://127.0.0.1:8080` and sign in.

The default recognition method is **None (text only)**, so starting only the app is supported. Choose **Browser speech service** in Settings to use browser-provided recognition, or **Self-hosted** to use the Speaches container. For self-hosted recognition, the first preparation downloads the multilingual Whisper model into the persistent `session-annotator_speaches_models` volume. The app shows its readiness state; allow the download to finish before recording. The model supports the 100 recognition languages listed in Settings, including English and French, without separate language packs.

Browser microphone recording requires permission and a secure context (HTTPS or localhost). Browser speech recognition may process audio through an online service selected by the browser. Self-hosted mode sends audio to the separate Speaches container on the Compose network.

![Session Annotator owner sign-in form](images/sign-in.png)

*The sign-in form appears before the private workspace.*

The default network binding is loopback. For access from a trusted private LAN, set `APP_BIND_IP` to the host's private LAN address. Do not expose the service through public port forwarding. For access outside the LAN, use a private authenticated network such as a VPN.

## Portainer Git-backed Stack

Create a Stack from the project's Git repository and use `docker-compose.yml` as the Compose path. Supply the following values in the Stack's environment settings; do not commit actual values to the repository.

| Variable | Purpose | Example |
| --- | --- | --- |
| `APP_PASSWORD` | Owner sign-in password, at least 12 characters | Set privately in Portainer |
| `APP_SECRET` | Cookie signing secret, at least 32 random characters | Set privately in Portainer |
| `APP_BIND_IP` | Host interface to bind | VM's private LAN address |
| `APP_PORT` | Host port | `8080` |
| `DATA_PATH` | Persistent host directory for session media | `/path/on/host/session-data` |
| `PUBLIC_BASE_URL` | HTTPS origin, when configured | Leave empty for private HTTP |

Use a fixed `DATA_PATH` across Stack updates. The Docker Compose project creates and uses the persistent named volume `annotator_db` for SQLite. The optional speech service stores downloaded model files in `session-annotator_speaches_models`. Keep these volumes when recreating the Stack. To omit the speech service, start only the `annotator` service; the configured default remains text-only.

## Existing data layout

The current release stores SQLite in the named volume `annotator_db`, mounted at `/database`, while uploaded recordings and transcript files remain under `DATA_PATH`, mounted at `/data`. If upgrading an earlier deployment that stored `annotator.sqlite3` in `DATA_PATH`, use the migration steps below before starting this version so existing annotations are retained.

### Move an existing database into the named volume

Stop the old Stack before copying SQLite. Replace `/absolute/path/to/DATA_PATH` with the same host directory currently mounted at `/data`:

```sh
docker volume create annotator_db
docker run --rm \
  -v annotator_db:/database \
  -v "/absolute/path/to/DATA_PATH:/source:ro" \
  alpine:3.22 sh -eu -c 'if [ -f /source/annotator.sqlite3 ]; then test ! -e /database/annotator.sqlite3; cp -p /source/annotator.sqlite3 /database/annotator.sqlite3; fi'
```

The command leaves the source database untouched and refuses to overwrite a database already in the destination volume. If the source database is absent, the app initializes a new one at startup. After the copy, deploy the new Stack with the same `DATA_PATH`.
