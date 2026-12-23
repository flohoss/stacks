# Docker Compose Stacks

A collection of self-hosted Docker Compose stacks with automated dependency updates via Renovate.

## Stacks

| Stack                         | Services                                             |
| ----------------------------- | ---------------------------------------------------- |
| [beszel](beszel/)             | hub, agent                                           |
| [dawarich](dawarich/)         | dawarich, db, redis, photon                          |
| [dockhand](dockhand/)         | dockhand, hawser                                     |
| [esphome](esphome/)           | esphome                                              |
| [fanout](fanout/)             | fanout                                               |
| [forgejo](forgejo/)           | forgejo, db                                          |
| [freshrss](freshrss/)         | freshrss                                             |
| [gatus](gatus/)               | gatus                                                |
| [glance](glance/)             | glance                                               |
| [gocron](gocron/)             | gocron                                               |
| [immich](immich/)             | immich, machine-learning, redis, db                  |
| [matrix](matrix/)             | matrix, db, signal, telegram, whatsapp, meta         |
| [memos](memos/)               | memos                                                |
| [mittagskarte](mittagskarte/) | mittagskarte                                         |
| [nginx](nginx/)               | nginx                                                |
| [ntfy](ntfy/)                 | ntfy                                                 |
| [outline](outline/)           | outline, db, redis                                   |
| [paperless](paperless/)       | paperless, db, redis                                 |
| [pocket-id](pocket-id/)       | pocket-id                                            |
| [seafile](seafile/)           | seafile, seadoc, notification, onlyoffice, db, redis |
| [snapotter](snapotter/)       | snapotter                                            |
| [traefik](traefik/)           | traefik, crowdsec, crowdsec-dashboard                |
| [vaultwarden](vaultwarden/)   | vaultwarden                                          |

Each stack reads its configuration from environment variables (`DIRECTORY`, `DOMAIN`, and per-stack secrets), so the same compose file runs on any host.

## Automated Updates

This repository uses [Renovate](https://github.com/renovatebot/renovate) to automatically:

- Check for new Docker image versions daily
- Pin image digests for security and reproducibility

Every image is digest-pinned. Databases use a pinned major version (`postgres:17`, `mariadb:10`, `redis:8`), and [db.sh](db.sh) carries matching fallback digests that Renovate tracks too.

## Unraid Compatibility

Every runtime service carries the Unraid management label `net.unraid.docker.managed=composeman`. Application services additionally have an icon and, where applicable, a WebUI URL:

- `net.unraid.docker.webui=<service-url>`
- `net.unraid.docker.icon=<icon-url>`

The only exception is the root `format` helper, which is a local development tool rather than a runtime service.

## Reverse Proxy

[traefik/](traefik/) terminates TLS (Let's Encrypt via the Hetzner DNS challenge) and discovers stacks through its Docker provider. Proxied stacks carry `traefik.*` router labels, and their entrypoints are `https-local${ENTRYPOINT:+,https-${ENTRYPOINT}}` — routers always listen on the local entrypoint and additionally on the public one when a stack's environment sets `ENTRYPOINT=public`.

Every router also carries `middlewares=${MIDDLEWARES}`, which composes with the middleware chain Traefik attaches to the entrypoints themselves (`crowdsec`, `security-headers`, and `ratelimit-public` on the public entrypoints live in [traefik/compose.yml](traefik/compose.yml), not in the stacks). A stack's environment can set `MIDDLEWARES` to a comma-separated list — e.g. `MIDDLEWARES=oidc@file` — to add router-level middleware on top of the entrypoint defaults. When the variable is unset the label is empty and only the entrypoint chain applies. Routers that need in-stack middlewares (the Seafile path prefixes) always append `MIDDLEWARES` after them.

Only services with a `traefik.enable=true` label are discovered, because the provider runs with `exposedByDefault=false`. Two stacks are deliberately not proxied and are reached over a published loopback port instead: [dockhand](dockhand/) and its agent [hawser](dockhand/hawser/).

CrowdSec runs alongside Traefik as a bouncer. Its parser, acquisition and simulation configuration is mounted from `${DIRECTORY}/crowdsec` and is not part of this repository.

Published ports default to `127.0.0.1`; set `HOST_BINDING` to change the binding while keeping it loopback-only. A value with only a port, such as `8081`, binds on all host interfaces. The deliberate public-binding exceptions are Traefik (`80`, `81`, `443`, `444`), Forgejo SSH (`30:22`) and ESPHome (`6055:6055`). The Beszel agent uses `network_mode: host`.

## Networks

Each service runs on its own external Docker network, and Traefik is attached to all of them. A container therefore reaches nothing but its own network, and the reverse proxy is the only way in from the host. Services that genuinely need to talk to each other share one network — for example, `db` and `redis` companions stay on the project-local network Compose creates.

Networks are pre-created rather than managed by Compose, because several projects across repositories join the same bridge and each one needs a fixed subnet. Every network gets a dedicated `/24` with a dynamic address range, so Docker assigns each container a free address from a predictable window. No address is pinned in a compose file, so stacks can be reordered, recreated or scaled without conflicts.

A service joins its network and tells Traefik which one to use:

```yaml
services:
  vaultwarden:
    labels:
      - traefik.docker.network=vaultwarden
    networks:
      - vaultwarden

networks:
  vaultwarden:
    external: true
```

`traefik.docker.network` is required on every routed container — Traefik is attached to all networks, so without the label the provider would pick an arbitrary address.

Two things to keep in mind when adding a service:

- Give it its own network unless it must talk to a neighbour; shared networks are the exception, not the default.
- Services behind a trusted-proxy setting must list their own network range, not a shared default. Where the app matches proxies by prefix rather than CIDR, list the proxy's exact address.

## Notes

- Dependencies have healthchecks where needed, and dependent services wait for them to become healthy
- `compose.yml` at the repository root is a development helper running Prettier over the tree

## Database Backups

[db.sh](db.sh) dumps or restores a database volume using plain Docker, so the compose project and the stack definition are not needed:

```sh
./db.sh backup  --volume immich_db --file ./immich.sql.gz
./db.sh restore --volume immich_db --file ./immich.sql.gz
./db.sh restore --volume seafile_db --engine mariadb --file ./seafile.sql
```

The database image, user and data directory are read from the container that owns the volume, so they keep matching the stack. Backup reuses that container when it is running, restore starts a temporary server on the volume. Stop the stack before restoring. See `./db.sh --help` for all options.

## License

This repository contains configuration files for various open-source projects. Each service is subject to its own license.
