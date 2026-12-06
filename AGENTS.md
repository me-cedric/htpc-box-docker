# Agent Instructions

## Project Overview

Docker Compose HTPC stack: media automation, reverse proxy, VPN, home automation, and cloud storage on a TrueNAS host with NVIDIA GPU.

## Architecture

- **Reverse proxy**: Traefik with Let's Encrypt ACME (HTTP challenge)
- **Auth**: PocketID (OIDC IdP) → `traefik-oidc-auth` plugin (version pinned in the traefik `command:`) → middlewares in `traefik-dynamic/oidc-auth.yml`
- **Media pipeline**: Prowlarr → Radarr/Sonarr → qBittorrent (via Gluetun VPN) → Plex (NVIDIA HW transcode)
- **Network**: All services on `npm_proxy` bridge (192.168.89.0/24) with static IPs; exception: Home Assistant uses `network_mode: host` for mDNS discovery
- **Storage**: NAS mounts via `.env` vars `$CONFIG` (app configs) and `$ROOT` (media library)

## Key Conventions

### Adding a New Service

Follow the existing pattern in `docker-compose.yml`:

1. Use `<<: *common-keys-media` anchor (sets network, public DNS, restart policy, `no-new-privileges`, `ulimits.core: 0`, json-file log rotation)
2. Assign a **unique static IP** on `npm_proxy` (next available in 192.168.89.x)
3. Set `mem_limit` on every container
4. Use `<<: *common-env` for PUID/PGID/TZ
5. Add Traefik labels (copy from an existing service and adjust):
   - Router rule: `Host(\`<name>.${SERVERNAME}\`)`
   - Middlewares: `oidc-auth-admin@file` (admin) or `oidc-auth-user@file` (regular users); add `security-headers@file` where the service handles its own auth
   - TLS via `certresolver=letsencrypt`
6. Updates: no Watchtower. A cron job on the host runs `docker compose pull` (see README). Pin a tag only when upstream asks for it (example: `pocket-id:v2`).
7. Add `depends_on: [traefik]`
8. Expose only internal port (no host-mapped ports unless required, e.g., Plex 32400)

### Auth Middleware Levels

| Middleware | Access |
|---|---|
| `oidc-auth-admin@file` | Group `credentials-admin` only (infrastructure/config services) |
| `oidc-auth-user@file` | Groups `credentials-admin`, `requester`, `user` (media request/consumption services) |

### Theming

LinuxServer.io images: add `DOCKER_MODS: ghcr.io/themepark-dev/theme.park:<app>` + `TP_THEME: overseerr`.

### Environment Variables (`.env`)

Required vars: `PUID`, `PGID`, `TZ`, `CONFIG`, `ROOT`, `SERVERNAME`, `EMAIL`, `ENCRYPTIONKEY`, `HOST_IP`, `NETWORK`, `VPN_USER`, `VPN_PWD`, `VPN_COUNTRY`, `RADARR_API_KEY`, `SONARR_API_KEY`, `MYSQL_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `DUPLICATI__WEBSERVICE_PASSWORD`.

### Secrets

OIDC credentials (`OIDC_SECRET`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`) live in `.env`, which is not committed. See `.env.example`. Never write real values into the repo or docs.

### NAS mount (`ROOT`)

- Every `${ROOT}` bind mount uses long syntax with `bind.propagation: rslave`, so a host remount reaches running containers. Keep this on any new `${ROOT}` mount.
- `plex-server` also mounts `${ROOT}/.mounted` (`create_host_path: false`) and its healthcheck runs `test -f /media/.mounted`. The user creates the marker once with `touch /mnt/nas-share/.mounted`.
- Do not add `depends_on` for host mounts. Compose cannot see them. Ordering is a systemd drop-in on the host. See [docs/troubleshooting.md](docs/troubleshooting.md).

### Memory limits

- `flaresolverr` (headless Chromium) needs `mem_limit: 1536m` and `shm_size: 512m`. A 512m cap caused memcg OOM kills.
- `homeassistant` is `1536m`.
- Do not lower these without checking `docker stats` first.

### Hardening note

The anchor does **not** set `read_only`, `cap_drop`, `tmpfs` or `pids_limit`. An earlier hardening pass was reverted. Do not assume those exist. If you re-add them, expect the runtime failures documented in git history (LinuxServer s6 logs in `/var/log`, the Traefik plugin cache in `/plugins-storage`, nginx cache dirs).

## Commands

```bash
# Start the full stack
docker compose up -d

# Restart a single service
docker compose restart <service>

# View logs
docker compose logs -f <service>

# First-time PlexTraktSync setup
docker compose run --rm plextraktsync sync

# Install HACS into Home Assistant
bash install-hacs.sh
```

## File Map

| File | Purpose |
|---|---|
| `docker-compose.yml` | Full stack definition (~30 services) |
| `.env` | All environment variables (not committed) |
| `traefik-dynamic/oidc-auth.yml` | OIDC middlewares and security headers (mounted into Traefik) |
| `docs/troubleshooting.md` | Incident notes: OOM kills, NAS mount ordering |
| `config.example.js` | Template for `config.js` (cross-seed) |
| `homeassistant-configuration.yaml` | HA config mounted read-only into container |
| `nginx.conf.example` | Nginx reverse-proxy template for TrueNAS UI |
| `install-hacs.sh` | One-time HACS installer script |
| `TO_CHECK.md` | Ideas for new containers to evaluate |

## Pitfalls

- **Port 8123 conflict**: qBittorrent WebUI uses 8123 via Gluetun; Home Assistant is on 8124.
- **Host networking**: Home Assistant uses `network_mode: host` — incompatible with `common-keys-media` anchor and Docker networks. Traefik reaches it via `HOST_IP:8124`.
- **GPU services**: Plex and Tdarr reserve the NVIDIA GPU; both need `NVIDIA_VISIBLE_DEVICES` and deploy resource reservations.
- **qBittorrent networking**: Runs via `network_mode: service:gluetun` — its Traefik labels are on the `gluetun` container, not qBittorrent itself.
