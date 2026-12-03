# Provenance — Redis (`8.12.0-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/redis/redis
- Revision built: `8.12.0` (commit `215f2e33da9dfb2e0783cdd3a7acd29f8f6e9dd2`)
- Source tree: `75a1fa0f33a79f47b2831f97d45695ce6fa8a5f979d76bf34020c772a31ebedf` over 1961 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796194280` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/redis:8.12.0-CE-ubuntu24.04-r2` — index digest `sha256:a2473e1ed13c46a1a0f1cb1b50cc542a54c2d750b14c29f2c0a391449a518ed7` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:556888386c05b859a4efeab4d67be5aef4c741d224d7f606cf60f8536878f687` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/redis:8.12.0-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 23 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 3, pins in the kit's dockerfiles 5, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-redis-8.12.0-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-redis-8.12.0-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/redis/trail/8.12.0-CE-ubuntu24.04-r2.

