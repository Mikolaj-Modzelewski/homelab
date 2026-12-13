# Homelab

This is the Docker stack I use in my homelab (Raspberry Pi 5). It features basic services that any privacy-conscious person can use to lessen their reliance on our big tech overlords. Compared with the upstream stacks, I also added minor security improvements to networking and isolation.

The whole stack starts with one command:

```bash
docker compose up -d
```

## Services

| Service       | Address                                   | Purpose                    |
| ------------- | ----------------------------------------- | -------------------------- |
| Jellyfin      | `http://<server>:8096`                    | Media streaming            |
| qBittorrent   | `http://<server>:8080`                    | Media sharing / sourcing   |
| Pi-hole       | `http://<server>:1010/admin`              | Ad blocking / local DNS    |
| wg-easy (VPN) | `http://<server>:51821`, VPN: `51820/udp` | Remote point of entry      |
| Immich        | `http://<server>:2283`                    | Media backups / management |

## Design choices

I decided not to use HTTPS because of the added complexity. I mitigate this by using a VLAN that allows only trusted devices, which minimizes the chance of a MitM attack. Remote access goes only through the WireGuard VPN, which is encrypted. Because of the obvious trade-offs, this might change in the future.

No container loads a whole `.env` file (`env_file`). Instead, each compose file passes every container only the variables it needs, which follows PoLP. At the same time, a single global `.env` remains the one place to configure the whole stack.

I disabled transcoding in Jellyfin (including remuxing) and hardware acceleration. The Raspberry Pi 5 has no hardware encoders and no H.264 decoder, so these operations exhaust the server's resources to the point of crashing. As a result, some media may refuse to play if the client does not support the codec being served.

## Security improvements

- Each stack has its own Docker network, so containers from different stacks cannot reach each other. Immich's four containers share one network, because they need to communicate. Postgres and Redis publish no ports, so they are reachable only from inside it.
- I removed the `SYS_MODULE` capability and the `/lib/modules` mount from wg-easy. With them, a compromised container could load kernel modules into the host kernel, which amounts to full host access. The host kernel loads the `wireguard` module on its own. `NET_RAW`, which is listed instead, is part of Docker's default capabilities anyway.

## Structure

```
compose.yaml                   master compose file (includes all stacks)
.env.example                   global .env template
stacks/<service>/compose.yaml  per-service compose file
stacks/<service>/config/       service-specific config files
stacks/immich/.env             Immich's own .env (default values, default DB password)
```

Each stack is the original upstream compose file plus only the changes required on my server (marked with a `Change:` comment). To update Immich's stack, replace `stacks/immich/compose.yaml` with the file from the Immich release and carry over the `Change:` edits.

## Environment variables

- `stacks/immich/.env` holds the default values for the Immich stack.
- The root `.env` (not committed; the template is `.env.example`) takes precedence. It overrides the defaults in the compose files and in `stacks/immich/.env`. This is where the real `DB_PASSWORD` goes.
- The env files are only used by Docker Compose to fill in `${...}` placeholders. Containers never see them. For example, `immich-machine-learning` does not receive the database password.

## Host-mounted directories

| Path                        | Content                                     |
| --------------------------- | ------------------------------------------- |
| `/srv/Movies`, `/srv/Shows` | Jellyfin libraries, shared with qBittorrent |
| `/srv/Downloads`            | qBittorrent downloads (miscellaneous files) |
| `/srv/Gallery`              | Immich gallery                              |
| `/srv/postgres`             | Immich database                             |

The paths can be changed in the global `.env`.

## Prerequisites

- A 64-bit Linux host (arm64 or amd64) with a kernel that provides WireGuard 5.6+.
- Docker Engine with the Compose plugin v2.20+ for `include` support.
- Free host ports: `53` (TCP/UDP), `67/udp`, `1010`, `4443`, `2283`, `6881` (TCP/UDP), `8080`, `8096`, `8920`, `51820/udp`, `51821`. Port 53 in particular must not be taken by a local resolver (for example, the `systemd-resolved` stub listener).
- Media directories owned by the user that Jellyfin and qBittorrent run as (`PUID=1000`, `PGID=100`). If Docker creates them on its own, they are owned by root, and qBittorrent cannot write to them:
  ```bash
  sudo mkdir -p /srv/{Movies,Shows,Downloads}
  sudo chown -R 1000:100 /srv/{Movies,Shows,Downloads}
  ```
- The global env file with a database password of your own (letters and digits only):
  ```bash
  cp .env.example .env   # then set DB_PASSWORD
  ```
- On the router: forward `51820/udp` to the server (VPN), and give out the server's IP as the DNS server (Pi-hole). Set it to static.

## First run

- **Jellyfin:** browser setup for admin account. The libraries are preconfigured. Then turn off transcoding for each user (Dashboard → Users → user → _Media playback_): uncheck playback that requires audio transcoding, video transcoding, and conversion without re-encoding. These are per-user settings in Jellyfin's database, so they cannot be shipped in the config.
- **qBittorrent:** the temporary WebUI password is printed in `docker logs qbittorrent`. Set your own in the WebUI settings. To download media straight into the libraries, use `/Movies` or `/Shows` as the save path (for example, via categories).
- **Pi-hole:** the password is random and printed in `docker logs pihole`. Set your own with `docker exec -it pihole pihole setpassword`.
- **wg-easy:** browser setup for admin account, then the public address or DDNS name and port `51820` that clients connect to.
- **Immich:** browser setup. The first registered user becomes the admin.
