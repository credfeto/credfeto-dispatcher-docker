# credfeto-dispatcher-docker

Docker compose for the [dispatcher](https://github.com/credfeto/credfeto-dispatcher) bot, with a
`watchtower` that keeps it on its `latest` image.

| Service          | Image                                     | Host port        |
|------------------|-------------------------------------------|------------------|
| `watchtower`     | `nickfedor/watchtower:latest`             | none             |
| `dispatcher-bot` | `ghcr.io/credfeto/dispatcher-bot:latest`  | `8081` (HTTPS)   |
| `valkey`         | `valkey/valkey:9-alpine`                  | none             |

## Operations

Use these scripts from the repository root:

```bash
./install
./update
./reset
```

`install` installs and starts `credfeto-dispatcher.timer`, which runs `./update` every five minutes.

## Required local files

- `dispatcher/appsettings-local.json`
- `.env` (copy from `env.example`), with `VALKEY_PASSWORD` set to a random value (for example
  `openssl rand -hex 32`); `update` stops if it is empty. Never commit `.env`.

## Data volume

`dispatcher-bot` keeps its snapshot in the external `dispatcher-data` volume, mounted at
`/usr/src/app/data`. The volume is managed outside this repository: neither `install` nor `update`
creates it, and `docker compose up` fails if it does not exist.

## Valkey

`valkey` (container `dispatcher-valkey`) is the dispatcher's key/value store. It is not published
on the host: only `dispatcher-bot` can reach it, as `valkey:6379` on the internal `valkey` network,
with the password from `VALKEY_PASSWORD` (passed to the bot as `Valkey__Host`, `Valkey__Port` and
`Valkey__Password`). It runs with append-only persistence (`appendonly yes`, no RDB snapshots), a
256 MB memory cap and `noeviction`, so a full store returns errors rather than dropping keys. Its
data lives in the `dispatcher-valkey` volume, which compose creates on first start and keeps across
recreates and image updates. The image is pinned to major version 9, so `watchtower` picks up
patch and minor releases.

## Watchtower

`watchtower` only updates the containers labelled with its scope, `dispatcher`, so it can share a
host with other stacks that run their own `watchtower`. `WATCHTOWER_SCHEDULE` in `.env` is a 6-field
cron expression (seconds first); it defaults to `0 * * * * *` (every minute).

## Host firewall (ingress)

`install` and `update` (after `docker compose up`) run `firewall/configure` as root. It loads an
nftables table, `inet dispatcher_ingress`, through `dispatcher-ingress-firewall.service`, which
starts before Docker so there is no unfiltered window after a reboot. firewalld cannot filter
Docker-published ports (Docker DNATs them and firewalld accepts DNATed traffic before its own
rules), so the table hooks the forward path ahead of both and matches the original (published)
destination port.

Only the reverse proxies (`192.168.140.250`, `192.168.140.251` and `2a02:8010:61d5:140::250`,
`::251`) may open new connections to the published port `8081` (dispatcher-bot).

`DISPATCHER_FIREWALL_ENFORCE` in `.env` picks the verdict for anything else:

- `false` (default): observation mode. Unmatched connections are allowed and logged with the prefix
  `dispatcher-ingress-unmatched:` (`journalctl -k --grep dispatcher-ingress-unmatched`).
- `true`: unmatched connections are dropped.

Run in observation mode first, check the log for legitimate callers, then set
`DISPATCHER_FIREWALL_ENFORCE=true` and run `./update`. `nft list table inet dispatcher_ingress`
shows the live rules.

## Update flow

Run the `update` script to pull the repo and redeploy containers. During `update`:

- `certs/dispatcher.pfx` is created automatically (self-signed, with `openssl`) if it does not
  exist. If it exists as an empty directory, `update` removes it and recreates the file; a non-empty
  directory fails with an explicit error.
- When the pull brings a new commit, `update` re-runs itself, so new steps apply on the same run.

To regenerate the certificate, delete `certs/dispatcher.pfx`, run `./update`, then recreate the
container, because a running container's file bind mount keeps pointing at the old certificate:

```bash
sudo docker compose up -d --force-recreate dispatcher-bot
```

## Moving from credfeto-notification-bot-docker

The dispatcher used to run from `credfeto-notification-bot-docker`. To move it:

1. In the old checkout, stop and remove the container, because its name is reused here:
   `sudo docker compose stop dispatcher-bot` then `sudo docker compose rm -f dispatcher-bot`.
2. Clone this repository and copy across, from the old checkout:
   - `dispatcher/appsettings-local.json`
   - `certs/dispatcher.pfx` (optional: `update` makes a new self-signed one if it is missing)
   - `.env`, renaming `NOTIFY_FIREWALL_ENFORCE` to `DISPATCHER_FIREWALL_ENFORCE`
3. On the same host, the existing `dispatcher-data` volume and `/data/dispatcher` are reused as they
   are. On a new host, copy `/data/dispatcher` across first (with the bot stopped), so the snapshot
   is not lost, and create the `dispatcher-data` volume over it before running `update`.
4. Run `./install`, then `./update`.
5. Check the dispatcher answers through the reverse proxies before the old stack drops it.

On a new host, also point the reverse proxies' backend for port `8081` at it.

## Changelog

View [changelog](CHANGELOG.md).

## Contributing

See [contributing guidelines](CONTRIBUTING.md).

## Security

See [security policy](SECURITY.md).

## Licence

This project is licensed under the [MIT Licence](LICENSE).
