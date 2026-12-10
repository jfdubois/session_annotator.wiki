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

Portainer's Git deployment clones the project and builds the web app from its Dockerfile. The Compose stack includes both the annotator and the Speaches speech recognition service. To deploy without Speaches, use the CLI command `docker compose up --build -d annotator` from the cloned project directory instead of deploying the full Portainer stack.

### Basic Git deployment

1. In Portainer, create a Stack using the project's Git repository and set **Compose path** to `docker-compose.yml`.
2. Set the environment variables below in the Stack's **Environment variables** section. Do not commit passwords, signing secrets, or private host details to the repository.
3. Set a stable `DATA_PATH` for uploaded recordings and transcripts. Keep it unchanged across updates.
4. Deploy the Stack.

| Variable | Purpose | Example |
| --- | --- | --- |
| `APP_PASSWORD` | Owner sign-in password, at least 12 characters | Set privately in Portainer |
| `APP_SECRET` | Cookie signing secret, at least 32 random characters | Set privately in Portainer |
| `DATA_PATH` | Persistent host directory for session media | `/path/on/host/session-data` |
| `APP_BIND_IP` | Host interface for the optional published port; defaults to loopback | `127.0.0.1` |
| `APP_PORT` | Host-published port for direct access; defaults to `8080` | `8080` |
| `APP_CONTAINER_PORT` | App's internal listening port; defaults to `8000` | `8000` |
| `PUBLIC_BASE_URL` | Public HTTPS origin when using HTTPS | `https://annotator.example.net` |

The Compose stack uses the named volume `annotator_db` for SQLite and `session-annotator_speaches_models` for downloaded Speaches models. Keep these volumes when recreating the Stack.

### Git deployment behind Traefik

The repository includes `deploy/portainer/compose.traefik.yml`, a Compose override for the v1.1.0 stack. It adds Traefik labels and connects the annotator to Traefik's existing Docker network. The app and Speaches remain on the Compose default network so the app can reach `http://speaches:8000`; Speaches is not exposed through Traefik.

Requirements:

- A Docker Standalone endpoint managed by Portainer, with the Git repository deployment option available.
- A Traefik container already running on that same Docker endpoint.
- The existing Docker network `traefik-nw`, shared by Traefik and the stack. The override creates `annotator-nw` for Session Annotator and Speaches and attaches the annotator to both networks.
- A private hostname, HTTPS `websecure` entrypoint, and a certificate resolver named `letsencrypt` configured in Traefik. If your entrypoint or resolver has another name, edit the override accordingly.
- The hostname must resolve through your approved private access path. Do not expose the app or its media publicly.

Deployment steps:

1. Create or edit the Stack using the project Git repository and `main` branch.
2. Set **Compose path** to `docker-compose.yml`.
3. Under **Additional paths**, add `deploy/portainer/compose.traefik.yml`. It must exist in the Git repository; Portainer merges it with the base Compose file.
4. Set the required environment variables below in Portainer. Keep these values in Portainer's Stack environment settings, not in the public Git repository.
5. Deploy or pull and redeploy the Stack.

| Variable | Purpose | Example |
| --- | --- | --- |
| `APP_PASSWORD` | Owner sign-in password, at least 12 characters | Set privately in Portainer |
| `APP_SECRET` | Cookie signing secret, at least 32 random characters | Set privately in Portainer |
| `PUBLIC_BASE_URL` | Full HTTPS origin used by the app | `https://annotator.example.net` |
| `TRAEFIK_HOST` | Hostname only, without scheme or path | `annotator.example.net` |
| `DATA_PATH` | Persistent host directory for session media | `/path/on/host/session-data` |
| `APP_PORT` | Host-published port for direct access | `5000` |
| `APP_CONTAINER_PORT` | App's internal listening port; used as Traefik's backend port | `3579` |

`PUBLIC_BASE_URL` and `TRAEFIK_HOST` must refer to the same hostname. Compose maps ports in `host:container` order: `APP_PORT=5000` and `APP_CONTAINER_PORT=3579` produce `5000:3579`, so direct access uses host port `5000` while the app listens inside its container on port `3579`. The Traefik override sets `traefik.http.services.session-annotator.loadbalancer.server.port` to `APP_CONTAINER_PORT`; with the standard Docker provider network route, Traefik targets the container's internal port, not the host-published port. It requests TLS certificates through the `letsencrypt` resolver. Leave `APP_BIND_IP` unset to keep direct host access loopback-bound; Traefik reaches the app over `traefik-nw`. Ensure Traefik is attached to this existing network. If setting `DATA_PATH` to a host path, make sure it exists and is writable by Docker. Preserve `DATA_PATH`, `annotator_db`, and `session-annotator_speaches_models` when updating the Stack.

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
