# Redis 8.12.1 — ReadyStack release `8.12.1-CE-ubuntu24.04-r1`

Generated 2026-12-06 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/redis:8.12.1-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:bbf663b9b60fed4410cd79633d6728eb8d0d15e4e2a32e3e9d2459b8b6d2b6d3` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:d2ef2e596d6f97d90ab347e735796c34214f8a7be73571c47b014a0bedee4b80` [`TARGET_DIGEST.txt`].
- **Upstream:** Redis 8.12.1 built from source at `8.12.1` of https://github.com/redis/redis — upstream notes: https://github.com/redis/redis/releases/tag/8.12.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `redis`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `8.12.0-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version 8.12.0 → 8.12.1.
- This release moves Redis from 8.12.0 to 8.12.1, a newer release of upstream's 8.12.x line. Upstream's release notes list what changed: https://github.com/redis/redis/releases/tag/8.12.1

## Security status at release (measured 2026-12-06)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `redis` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/redis:8.12.1-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Clients on other hosts can connect only after you set REDIS_PASSWORD (requirepass); without it the server accepts only in-container clients. The shipped configuration has no TLS: keep the port on a private network, or enable tls-port with your own certificates (redis-server is built with TLS support).

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:d2ef2e596d6f97d90ab347e735796c34214f8a7be73571c47b014a0bedee4b80`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 8 of 8 use cases passed (8 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **low** (ReadyStack package): VERIFY.md: VERIFY.md (lines 21-29) tells customers to run cosign verify-attestation for slsaprovenance1, spdxjson and a verification summary and says signed in-toto attestations are recorded in the… [`RSD-redis-ef930aea40`] (carried from `8.12.0-CE-ubuntu24.04-r1`, recorded there as `RSD-redis-ebeb70e34f`)

## Defects fixed

- 3 problems found before release and fixed before it shipped (3 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/redis:8.12.1-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

