# Provenance — PostgreSQL (`19.0-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/postgres/postgres
- Revision built: `REL_19_0` (commit `5c839a2a08b9b87a349be97371fac6c5a2873b10`)
- Source tree: `aaa2e0aedf24f46f7122ec89debf4b398f4cab901a120e1c599e2b8bd20bd3a0` over 7708 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796354137` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/postgresql19:19.0-CE-ubuntu24.04-r1` — index digest `sha256:89bbc30d7d6ef2bd589452bf88004a725a0446d1712d74649ea58be1904a8a1a` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:1478cc9fba11e2ca8d976d965c261523f5fc92f8150ec704bdd6055d94323b6a` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/postgresql19:19.0-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 24 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 4, pins in the kit's dockerfiles 5, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-postgresql19-19.0-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-postgresql19-19.0-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/postgresql19/trail/19.0-CE-ubuntu24.04-r1.

