# Installation

You need Docker with the Compose plugin.

```bash
curl -O https://raw.githubusercontent.com/__owner__/__APP__/main/compose.yaml
curl -o .env https://raw.githubusercontent.com/__owner__/__APP__/main/.env.example
docker compose up -d
```

Then open http://localhost:__PORT__. Edit `.env` first if you want another port, a pinned version or your own encryption key (see [Environment variables](Environment-variables)).

By default the app listens on this machine only (`APP_BIND_ADDRESS=127.0.0.1`). To reach it from other devices, turn sign-in on first, then set `APP_BIND_ADDRESS=0.0.0.0` or put it behind a reverse proxy or the Cloudflare tunnel.

The container runs as an unprivileged user with a read-only filesystem and no extra Linux capabilities. Your data lives in the `data` and `backups` volumes; keep using the same volumes when you update.

## Updating

```bash
docker compose pull
docker compose up -d
```
