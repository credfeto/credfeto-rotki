# credfeto-rotki

[rotki](https://rotki.com/) (portfolio tracking and accounting) run with Docker Compose, following the [rotki Docker guide](https://docs.rotki.com/requirement-and-installation/docker), with Watchtower keeping it on the latest release.

## Build Status

| Branch  | Status                                                |
|---------|-------------------------------------------------------|
| main    | [![Build: Pre-Release][pre-release-img]][pre-release] |
| release | [![Build: Release][release-img]][release]             |

## Services

- `rotki`: `rotki/rotki:latest`, the web UI and API on plain HTTP, published on host port `8084` (container port 80). It has a built-in health check (`/health` and `/api/1/ping`).
- `watchtower`: `nickfedor/watchtower:latest`, which pulls newer `:latest` images on `WATCHTOWER_SCHEDULE` (default `0 52 * * * *`, hourly at :52), recreates the containers with the same mounts and removes the old images (`WATCHTOWER_CLEANUP=true`). rotki's `stop_grace_period` of 20 seconds (as the rotki guide recommends) applies to Watchtower's restarts too.

## Data

Both are bind mounts under `/data/rotki`, never named Docker volumes:

- `/data/rotki/data` -> `/data`: the rotki user databases and settings.
- `/data/rotki/logs` -> `/logs`: `rotki.log` and its rotated files.

rotki runs as uid/gid `10001`, so `./update` creates both directories owned by `10001:10001` with mode 700. Use `sudo` to read them on the host. `/etc/machine-id` is mounted read-only so that the premium device identity stays the same when Watchtower recreates the container.

## Setup and updates

1. Copy `.env.example` to `.env` and set `ROTKI_SESSION_KEY` (`openssl rand -hex 32`). Docker Compose refuses to start rotki while it is unset or empty.
2. Run `./update`. It pulls the repo (and re-runs the new copy of itself), checks `.env` exists and sets it to mode 600, creates the data directories, then runs `docker compose pull` and `docker compose up -d --remove-orphans`.

Run `./update` again after any change to the repo or `.env`. Image updates between runs are Watchtower's job.

The image has no shell. To inspect the running backend, use `sudo docker exec rotki /opt/rotki/starling ctl status`.

## Configuration

Set these in `.env`:

| Key                           | Default         | Purpose                                                               |
|-------------------------------|-----------------|-----------------------------------------------------------------------|
| `ROTKI_SESSION_KEY`           | none (required) | Session authentication key; `openssl rand -hex 32`, keep it stable    |
| `ROTKI_PORT`                  | `8084`          | Host port the UI is published on (container port 80)                  |
| `ROTKI_SESSION_COOKIE_SECURE` | `forwarded`     | Session cookie `Secure` flag; `forwarded` follows `X-Forwarded-Proto` |
| `ROTKI_FIREWALL_ENFORCE`      | `false`         | `true` drops direct connections to the port; otherwise only logs them |
| `TZ`                          | `Europe/London` | Container timezone                                                    |
| `WATCHTOWER_SCHEDULE`         | `0 52 * * * *`  | Watchtower update schedule, 6-field cron with seconds first           |

## Security

The rotki API (`/api`, `/colibri`, `/ws`) is open to anyone who can reach the port, apart from the session check that `ROTKI_SESSION_KEY` turns on. Even with it, the pre-login calls stay open (listing and creating accounts) and there is no brute-force protection on sign-in. Never publish the port to the internet: reach it through the reverse proxies only.

### Ingress firewall

firewalld cannot filter Docker-published ports (Docker DNATs them, and firewalld accepts DNATed forwarded traffic before its zones and policies run), so `firewall/configure` loads an nftables table of its own, `inet rotki_ingress`, through `rotki-ingress-firewall.service` (ordered before `docker.service`, so a reboot never leaves the port unfiltered). It only looks at new connections to the published port (`ROTKI_PORT`) and accepts them from the two reverse proxies, `192.168.140.250`/`.251` and `2a02:8010:61d5:140::250`/`::251`.

Anything else is logged (30 a minute) with the prefix `rotki-ingress-unmatched:`. With `ROTKI_FIREWALL_ENFORCE=true` in `.env` it is also dropped; otherwise it still gets through. Deploy in observation mode first, check `journalctl -k -g rotki-ingress-unmatched` for anything legitimate (for example the proxies connecting from another IPv6 address), then set it to `true` and run `./update` again.

`./update` runs `firewall/configure`, which renders `/etc/credfeto-rotki/ingress.nft` from `firewall/ingress.nft.template`, checks it with `nft -c -f` and reloads the table. `rotki-firewall-sync.timer` (every 15 minutes) pulls the repo and re-runs it when anything under `firewall/` has changed. Inspect the live table with `sudo nft list table inet rotki_ingress`.

## Changelog

View [changelog][changelog].

## Contributing

See [contributing guidelines][contributing].

## Security policy

See [security policy][security].

## Licence

This project is licensed under the [MIT Licence][licence].

[changelog]: CHANGELOG.md
[contributing]: CONTRIBUTING.md
[licence]: LICENSE
[pre-release-img]: https://github.com/credfeto/credfeto-rotki/actions/workflows/build-and-publish-pre-release.yml/badge.svg
[pre-release]: https://github.com/credfeto/credfeto-rotki/actions/workflows/build-and-publish-pre-release.yml
[release-img]: https://github.com/credfeto/credfeto-rotki/actions/workflows/build-and-publish-release.yml/badge.svg
[release]: https://github.com/credfeto/credfeto-rotki/actions/workflows/build-and-publish-release.yml
[security]: SECURITY.md
