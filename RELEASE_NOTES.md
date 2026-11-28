# Redis 8.12.0 — ReadyStack release `8.12.0-CE-ubuntu24.04-r1`

Generated 2026-11-28 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/redis:8.12.0-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:4129bbe2ce6db1c0c14f35b90eb31358add1aa45fb847bd38e4c2816268d4160` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:b261e4a0273679e2600f5ddb9538cea7a5c120516fda0d537c364dce388c0427` [`TARGET_DIGEST.txt`].
- **Upstream:** Redis 8.12.0 built from source at `8.12.0` of https://github.com/redis/redis — upstream notes: https://github.com/redis/redis/releases/tag/8.12.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `redis`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `8.10.3-CE-ubuntu24.04-r4`.

## What changed in this release

- Upstream version 8.10.3 → 8.12.0.
- This release moves Redis from 8.10.3 to 8.12.0, a release of upstream's newer 8.12.x line. Upstream's release notes list what changed: https://github.com/redis/redis/releases/tag/8.12.0

## Security status at release (measured 2026-11-24)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `redis` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/redis:8.12.0-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Clients on other hosts can connect only after you set REDIS_PASSWORD (requirepass); without it the server accepts only in-container clients. The shipped configuration has no TLS: keep the port on a private network, or enable tls-port with your own certificates (redis-server is built with TLS support).

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:b261e4a0273679e2600f5ddb9538cea7a5c120516fda0d537c364dce388c0427`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 8 of 8 use cases passed (8 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **low** (ReadyStack package): VERIFY.md: VERIFY.md (lines 21-29) tells customers to run cosign verify-attestation for slsaprovenance1, spdxjson and a verification summary and says signed in-toto attestations are recorded in the… [`RSD-redis-ebeb70e34f`]

## Defects fixed

- 40 problems found before release and fixed before it shipped (40 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/redis:8.12.0-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

