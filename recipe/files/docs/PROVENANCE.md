# Provenance — Redis (`8.12.1-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/redis/redis
- Revision built: `8.12.1` (commit `ee35d3c2accbd98d304b2720cca576ea4ec88f9f`)
- Source tree: `75a1fa0f33a79f47b2831f97d45695ce6fa8a5f979d76bf34020c772a31ebedf` over 1961 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797067449` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/redis:8.12.1-CE-ubuntu24.04-r3` — index digest `sha256:468abeebeaf04b7f1a5941bab213acb8fd88a7f55482943c4308ca1e24c85db9` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:edf0dee29b1fa425998e40ff958d5c1adea3fde8a2283200d9755f1a6f2d85b0` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/redis:8.12.1-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 25 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 5, pins in the kit's dockerfiles 5, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-redis-8.12.1-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-redis-8.12.1-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/redis/trail/8.12.1-CE-ubuntu24.04-r3.

