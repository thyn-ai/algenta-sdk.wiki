# Versioning & Releases

Both packages — `algenta-sdk` on PyPI and `algenta-sdk` on npm — share **one version number**, because they wrap one API contract. Current line: `1.0.x`.

## Semantic Versioning

- **Patch** — bug fixes and documentation; no API surface change.
- **Minor** — backward-compatible additions (new methods, new optional fields).
- **Major** — breaking changes to exported symbols, required fields, or behavior, announced in advance.

The published contract guarantees a **90-day deprecation window** (`DEPRECATION_WINDOW_DAYS` in the generated contract) before any legacy name — `decision_engine`, `CodnaClient`, `DE_*` env vars — is removed.

Release history lives in [CHANGELOG.md](https://github.com/thyn-ai/algenta-sdk/blob/main/CHANGELOG.md) (Keep a Changelog format, one file for both packages).

## The signed-authorization release story

No artifact reaches PyPI/npm unless a closed loop of independent checks agrees. Every release built by [`release.yml`](https://github.com/thyn-ai/algenta-sdk/blob/main/.github/workflows/release.yml) is tied to:

1. a protected `sdk-vX.Y.Z` source tag in this repository;
2. the exact commit that tag points to;
3. a **release-authorization record** — [`releases/authorization/sdk-vX.Y.Z.json`](https://github.com/thyn-ai/algenta-sdk/tree/main/releases/authorization) — signed with **Ed25519** by Algenta's private engine repository *after the engine's test suite has validated that commit as releasable*, binding the commit and a SHA-256 digest of the generated contract files to the version being released.

Authorization records arrive in this repo automatically, as reviewable pull requests — they are never created here directly.

### The D0 gate

`release.yml`'s first job — **"verify release authorization (D0 — gates everything below)"** — runs [`scripts/verify_release_authorization.py`](https://github.com/thyn-ai/algenta-sdk/blob/main/scripts/verify_release_authorization.py) and refuses to build or publish anything unless **all** of the following hold:

1. The tag's version matches the authorization's `version`.
2. `git rev-parse HEAD` matches the authorization's `sdk_commit`.
3. The contract-file digest **recomputed from the checked-out tree by the script itself** (never trusted from the file) matches `contract_sha256`.
4. The Ed25519 `signature` verifies against the embedded Algenta release public keys (rotation adds a new `kid` entry instead of replacing, so already-authorized releases survive mid-rotation).

Everything downstream — builds, PyPI/npm publish, GitHub Release assets, signing — hangs off D0 through `needs:` chains. You can run the same check locally on any tag checkout:

```bash
python scripts/verify_release_authorization.py \
  --authorization-file releases/authorization/sdk-v1.0.14.json \
  --expected-version 1.0.14 \
  --repo-root .
```

## Verifying a downloaded release

Each [GitHub Release](https://github.com/thyn-ai/algenta-sdk/releases) cut since signing was added (September 2026) carries, next to the wheel, the sdist, and `release-manifest.json` (SHA-256 hashes of the published artifacts):

- a keyless [Sigstore](https://www.sigstore.dev/) signature bundle per asset (`<asset>.sigstore.json`), signed by the `release.yml` run itself;
- SLSA build provenance covering all three assets (`multiple.intoto.jsonl`), from the [SLSA generic generator](https://github.com/slsa-framework/slsa-github-generator).

With `VERSION` set to the release version (`VERSION=1.0.15` for tag `sdk-v1.0.15`):

```bash
pipx run sigstore verify identity "algenta_sdk-${VERSION}-py3-none-any.whl" \
  --bundle "algenta_sdk-${VERSION}-py3-none-any.whl.sigstore.json" \
  --cert-oidc-issuer https://token.actions.githubusercontent.com \
  --cert-identity "https://github.com/thyn-ai/algenta-sdk/.github/workflows/release.yml@refs/tags/sdk-v${VERSION}"

slsa-verifier verify-artifact "algenta_sdk-${VERSION}-py3-none-any.whl" \
  --provenance-path multiple.intoto.jsonl \
  --source-uri github.com/thyn-ai/algenta-sdk \
  --source-tag "sdk-v${VERSION}"
```

Two edge cases:

- A release published through `release.yml`'s `workflow_dispatch` path was signed from the dispatched branch, so its certificate identity ends in `@refs/heads/main` instead of the tag; the bundle records which.
- Releases published *before* asset signing existed were signed afterwards by `sign-existing-release.yml` (certificate identity names that workflow) and carry signatures but **no** SLSA provenance — provenance can only come from the original build.

## History note (September 2026)

Before this repository was made public, its git history was rewritten once to remove accidentally committed third-party fixture data. The authorization records for 1.0.8–1.0.11 still reference the pre-rewrite commits they were signed for (archived outside this repo); authorizations from the next release onward bind commits in the rewritten history. The published PyPI/npm artifacts for 1.0.8–1.0.11 are unaffected.

## Related

- [Security → Supply-chain verification](Security#supply-chain-verification) — the signed runtime wheels (a separate, complementary signature story)
- [releases/README.md](https://github.com/thyn-ai/algenta-sdk/blob/main/releases/README.md) — the canonical description of the authorization format
- [Contributing](Contributing) — why contract files can't be hand-edited (the digest above is why)
