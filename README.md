# credfeto-dispatcher-docker

Docker compose for the [dispatcher](https://github.com/credfeto/credfeto-dispatcher) bot.
`dispatcher-update.timer` keeps it on its `latest` image (see [Scheduled updates](#scheduled-updates)).

| Service          | Image                                     | Host port        |
|------------------|-------------------------------------------|------------------|
| `dispatcher-bot` | `ghcr.io/credfeto/dispatcher-bot:latest`  | `8081` (HTTPS)   |
| `valkey`         | `valkey/valkey:9-alpine`                  | none             |

## Operations

Use these scripts from the repository root:

```bash
./install
./update
./reset
```

`update` installs and starts `dispatcher-update.timer`, which runs `./update` once an hour (see
[Scheduled updates](#scheduled-updates)). `install` makes the certificate and configures the
ingress firewall; `reset` stops and removes the containers, prunes Docker, runs `install`, then
starts the stack again (`docker compose up -d --wait`).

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
recreates and image updates. The image is pinned to major version 9, so the scheduled update picks up
patch and minor releases.

## Scheduled updates

`update` installs and enables `dispatcher-update.timer`, which runs `update` as root through
`dispatcher-update.service` once an hour, at a fixed minute with no random delay. Nothing else
updates the containers. It replaces the old `credfeto-dispatcher.timer`, which ran `update` every 5
minutes; `install` removes that timer.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new
   `update` once.
2. When run by hand, or when the pull brought new commits, runs `install` (certificate, ingress
   firewall).
3. Pulls the images (`docker compose pull`) and runs `docker compose up -d --remove-orphans`,
   which recreates only the containers whose image or config changed, then removes dangling
   images (`docker image prune -f`). A run with nothing new recreates nothing.
4. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

A manual `update` and the timer both hold `/run/dispatcher-update.lock`, so they never overlap: a
manual run while the timer's run is active stops with an error, and a timer run while a manual one
is active is skipped. As root, `update` runs git as the checkout's owner, so the scheduled pull
leaves no root-owned files in the checkout.

| Variable        | Required | Default                              | Description                                                               |
|-----------------|----------|--------------------------------------|---------------------------------------------------------------------------|
| `UPDATE_MINUTE` | No       | minute of `WATCHTOWER_SCHEDULE`, `0` | Minute past each hour (`0`-`59`) at which `dispatcher-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old
`WATCHTOWER_SCHEDULE` still in `.env` (`0 17 * * * *` or `17 * * * *` gives minute `17`), so a host
keeps its old Watchtower slot without an `.env` edit; with neither set, the timer runs on the hour.
A schedule whose minute is not a single number (such as the old default `0 * * * * *`, every
minute) stops `update` before it changes anything: set `UPDATE_MINUTE` instead. After changing
`UPDATE_MINUTE`, run `./update` to apply it.

To update by hand and check the timer:

```bash
./update
systemctl list-timers dispatcher-update.timer
journalctl -u dispatcher-update.service --since -1d
```

## Host firewall (ingress)

`install` (and so a manual `update`, or one that pulled new commits) runs `firewall/configure` as
root. It loads an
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

Run the `update` script to pull the repo and redeploy containers (the timer runs it hourly).
During `update`:

- `certs/dispatcher.pfx` is created automatically by `install` (self-signed, with `openssl`) if it
  does not exist. If it exists as an empty directory, `update` removes it and recreates the file; a non-empty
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
