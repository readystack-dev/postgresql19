# PostgreSQL 19.0 — ReadyStack release `19.0-CE-ubuntu24.04-r1`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/postgresql19:19.0-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:89bbc30d7d6ef2bd589452bf88004a725a0446d1712d74649ea58be1904a8a1a` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:1478cc9fba11e2ca8d976d965c261523f5fc92f8150ec704bdd6055d94323b6a` [`TARGET_DIGEST.txt`].
- **Upstream:** PostgreSQL 19.0 built from source at `REL_19_0` of https://github.com/postgres/postgres — upstream notes: https://github.com/postgres/postgres/releases/tag/REL_19_0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `postgres`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.

## What changed in this release

- First ReadyStack release of PostgreSQL 19.0.
- First ReadyStack release of PostgreSQL 19: 19.0 compiled from source (tag REL_19_0) with the build, chiselled Ubuntu 24.04 runtime, entrypoint, non-root postgres user (uid 999), data directory /var/lib/postgresql/data and port 5432 of readystack/postgresql. It is a separate image: readystack/postgresql stays on PostgreSQL 18 and keeps receiving 18.x releases. PostgreSQL 19 cannot open a data directory PostgreSQL 18 wrote; the admin handbook's Upgrading section moves the data with pg_dumpall from the 18 server and a restore into this image on a new volume.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `postgres` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/postgresql19:19.0-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Never use POSTGRES_HOST_AUTH_METHOD=trust on a reachable network: it disables password checks for every TCP connection.
- **Before exposing this service:** Connections are not encrypted: the image has no server certificate configured, so keep port 5432 on a private network or configure ssl with your own certificate.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:1478cc9fba11e2ca8d976d965c261523f5fc92f8150ec704bdd6055d94323b6a`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 6 of 6 use cases passed (6 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-04).

## Defects fixed

- 36 problems found before release and fixed before it shipped (36 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/postgresql19:19.0-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

