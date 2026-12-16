# AGENTS.md

Self-hosted homelab services, one Docker Compose stack per directory. Nothing is built from source here: every stack pulls published images. The repo holds config only. Runtime data lives next to each compose file and is gitignored.

## Layout

Each top-level directory is one independent stack:

```
<service>/
  docker-compose.yml   # always this filename
  .env.example         # template for secrets/host-specific values (if the stack needs any)
  .gitignore           # lists every bind-mounted data dir for this stack
```

Exceptions: `immich/example.env` (upstream's name), `homeassistant/.env-example`, and `pihole/fix_ubunti.sh` (one-off host fix that frees port 53 from systemd-resolved).

Stacks: archiveteam-warrior, bookstack, cloudflare-ddns, dockhand, homarr, home-automation (Wyoming piper/whisper/openwakeword), homeassistant (HA + mosquitto + zigbee2mqtt + zwave-js-ui), immich, isponsorblocktv, localdash, media (*arr + nzbget + plex), paperless-ngx, paseo, pihole, tailscale-dns (CoreDNS split DNS), tor, traefik, unifi, vikunja.

## Usage

```sh
cd <service>
cp .env.example .env   # then fill in values
sudo docker compose pull
sudo docker compose up -d
```

Validate a change without starting anything: `docker compose config -q` (run from the stack's directory; needs a `.env` if the file references `${VARS}`).

## Conventions for adding or editing a stack

- New stack = new directory with `docker-compose.yml`, plus `.env.example` and `.gitignore` when relevant. Commit message style: `Add <service>`, `Update <service> ...`, or `<service>: <change>`.
- No top-level `version:` key (removed repo-wide).
- Prefer bind mounts to `./<name>` in the stack dir for persistent data, and add each one to that stack's `.gitignore`. Named volumes are fine too (dockhand, immich, localdash use them).
- `restart: unless-stopped` is the default; a few upstream-derived files use `always`.
- linuxserver.io images use `PUID=1000`, `PGID=1000`, and usually `UMASK=002`.
- Timezone is US Eastern: `TZ=America/New_York`.
- Secrets go in `.env` (gitignored by the root `.gitignore`), referenced as `${VAR}`. Commit an `.env.example` with blank or placeholder values. Never commit a real `.env` or other secret file (paperless-ngx's `.docker-compose.env` is gitignored for this reason).
- Some files are copied from upstream (immich, paperless-ngx, pihole) and keep upstream comments. When updating them, pull from the upstream release's compose file rather than rewriting.

## Host specifics (don't "fix" these)

Files are written for specific machines and contain absolute paths and device IDs on purpose:

- Media paths: `/media/Media`, `/media/TV`, `/media/Music`, `/media/Old Movies`, `/media/Files/paperless-ngx/...`, `/home/dan/downloads`, `/home/dan/tls-certs`.
- USB radios in homeassistant are mapped via `/dev/serial/by-id/...`; plex uses `/dev/dri` for hardware transcoding.
- Hostnames like `canuck` and `busstation` are Tailscale machines (see `homarr` `extra_hosts`, `vikunja` public URL).
- `network_mode: host`: homeassistant, plex, isponsorblocktv, cloudflare-ddns.
- Docker socket mounted: dockhand, homarr.
- traefik routes `<name>.${DOMAIN}` to each web UI's published host port via `host.docker.internal` (file provider, `traefik/dynamic/services.yml`). When adding a stack with a web UI or changing a web port, update that file too.
- tailscale-dns answers `*.h.driverdan.com` with canuck's Tailscale IP, for Tailscale clients only (split DNS set in the Tailscale admin console). The domain must match traefik's `DOMAIN`.

## Host port map

Check this before assigning a port to a new service, and update it when ports change.

| Port | Stack / service |
|---|---|
| 53 tcp/udp, 81 | pihole |
| 53 tcp/udp (100.66.31.51 only) | tailscale-dns |
| 80, 443 | traefik |
| 1883, 9001 | homeassistant / mqtt |
| 2283 | immich |
| 3000 | homeassistant / zwave-js-ui (websocket) |
| 3456 | vikunja |
| 3478/udp, 8080, 8443, 10001/udp | unifi |
| 6767 | paseo |
| 6789 | media / nzbget |
| 6875 | bookstack |
| 7575 | homarr |
| 7878, 8686, 8989, 9696 | media / radarr, lidarr, sonarr, prowlarr |
| 8000 | paperless-ngx |
| 8001 | archiveteam-warrior |
| 8002 | dockhand |
| 8010 | localdash |
| 8081 | homeassistant / zigbee2mqtt |
| 8091 | homeassistant / zwave-js-ui |
| 9001, 9030 | tor |
| 10200, 10300, 10400 | home-automation / piper, whisper, openwakeword |

Note: tor and mqtt both bind 9001, so they cannot run on the same host as written. The same goes for pihole and tailscale-dns on port 53.

## Safety

- Don't run `docker compose down -v`, delete data directories, or change volume paths without being asked. They hold live databases and media libraries.
- Changing a database image's major version (postgres, mongo, mariadb) needs a manual migration. Flag it; don't just bump the tag.
