[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fpostgresql19-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/postgresql19) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/postgresql19)](https://hub.docker.com/r/readystack/postgresql19)

# PostgreSQL: ReadyStack build kit

The offline build kit for the Docker image `readystack/postgresql19:19.0-CE-ubuntu24.04-r3`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [19.0-CE-ubuntu24.04-r3](https://github.com/readystack-dev/postgresql19/releases/tag/19.0-CE-ubuntu24.04-r3)
- Image: [`docker.io/readystack/postgresql19:19.0-CE-ubuntu24.04-r3`](https://hub.docker.com/r/readystack/postgresql19/tags), manifest digest `sha256:50a44f98327ea2bfc8baccab8b769524e3f8a959a55e84180bc67d6ea7cd430c`
- Product page: https://readystack.dev/products/postgresql19
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=postgresql19

## The image

Single container. A self-contained PostgreSQL 19.0 object-relational database server, compiled from source (./configure && make world-bin && make install-world-bin). The image IS the complete running instance — PostgreSQL itself IS the database, so there is NO external database and NO sidecar. On first boot the entrypoint runs initdb to create the cluster under PGDATA (/var/lib/postgresql/data), then runs `postgres` in the foreground. Runs fully NON-ROOT as the postgres user.

PostgreSQL is distributed under its upstream licence (PostgreSQL); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [19.0-CE-ubuntu24.04-r3 release](https://github.com/readystack-dev/postgresql19/releases/tag/19.0-CE-ubuntu24.04-r3): `ReadyStack-postgresql19-19.0-CE-ubuntu24.04-r3.tar.gz` (645.0 MB), SHA-256 `c60efb8d37208ffa24db777398c7aad456098162069b0c2a0a55b3b1a14a26d1`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-postgresql19-19.0-CE-ubuntu24.04-r3.rebuild.json.sigstore ReadyStack-postgresql19-19.0-CE-ubuntu24.04-r3.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-postgresql19-19.0-CE-ubuntu24.04-r3.tar.gz
cd 19.0-CE-ubuntu24.04-r3
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-postgresql19-19.0-CE-ubuntu24.04-r3.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/postgresql19/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
