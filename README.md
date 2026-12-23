# cloudflare-npm-ip-sync

[![Docker image](https://img.shields.io/badge/Docker-ghcr.io-2496ED?logo=docker&logoColor=white)](https://github.com/rajkumaar23/cloudflare-npm-ip-sync/pkgs/container/cloudflare-npm-ip-sync)
[![Build & push](https://github.com/rajkumaar23/cloudflare-npm-ip-sync/actions/workflows/build.yaml/badge.svg)](https://github.com/rajkumaar23/cloudflare-npm-ip-sync/actions/workflows/build.yaml)
![Go 1.23](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F48120?logo=cloudflare&logoColor=white)
[![License MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A small Go daemon that keeps an [Nginx Proxy Manager](https://github.com/NginxProxyManager/nginx-proxy-manager) access list synchronized with Cloudflare’s official IPv4 and IPv6 ranges.

<a href="docs/ip-sync-flow.svg">
  <img src="docs/ip-sync-flow.svg" alt="Flow from Cloudflare official IPv4 and IPv6 endpoints through the ip-sync loop into an Nginx Proxy Manager access list" width="900" />
</a>

Use it when your sites sit behind Cloudflare and you want the proxy to accept traffic only from Cloudflare’s published edge ranges. The tool refreshes the list on a schedule so new Cloudflare ranges are picked up automatically.

> [!IMPORTANT]
> `cloudflare-npm-ip-sync` replaces the `clients` array on the configured access list with the current Cloudflare ranges. Use a **dedicated access list** rather than one that also contains manually curated allow/deny entries.

## Configuration

Create a `.env` file, or pass the variables directly to Docker:

| Variable | Required | Example | Description |
|---|---:|---|---|
| `NPM_HOST` | yes | `https://npm.example.com` | Nginx Proxy Manager URL, including scheme and port if needed |
| `NPM_EMAIL` | yes | `admin@example.com` | Nginx Proxy Manager account email |
| `NPM_PASSWORD` | yes | `your-password` | Nginx Proxy Manager account password |
| `NPM_ACCESS_LIST_ID` | yes | `2` | Numeric ID of the dedicated Cloudflare access list |
| `SYNC_INTERVAL` | no | `1h` | Any valid Go duration, such as `30m`, `1h`, or `1h30m` |

The access-list ID is visible in Nginx Proxy Manager’s URL when editing the list.

## Run with Docker Compose

The included compose file uses the published multi-architecture image:

```yaml
services:
  app:
    image: ghcr.io/rajkumaar23/cloudflare-npm-ip-sync:main
    restart: always
    env_file: .env
```

Start it:

```bash
docker compose up -d
```

Logs report the result of each sync:

```bash
docker compose logs -f app
```

## Run from source

Requires Go 1.23+.

```bash
cp .env.example .env   # then fill in your values
go build -o ip-sync ./cmd/ip-sync
./ip-sync
```

The binary loads `.env` from its working directory when present. Environment variables set by the container take precedence.

## What it does each cycle

1. Fetches IPv4 ranges from `https://www.cloudflare.com/ips-v4`.
2. Fetches IPv6 ranges from `https://www.cloudflare.com/ips-v6`.
3. Logs in to the Nginx Proxy Manager API with the configured credentials.
4. Replaces the configured access list’s clients with `allow` entries for the current Cloudflare ranges.
5. Sleeps for `SYNC_INTERVAL`, then repeats.

## Notes

- The published image is built for `linux/amd64` and `linux/arm64/v8`.
- The image’s only runtime dependency is the Alpine base image.
- Cloudflare’s ranges are public; no Cloudflare API token is required.
- Because the program logs in to Nginx Proxy Manager, keep the host URL and credentials on a trusted management network.
