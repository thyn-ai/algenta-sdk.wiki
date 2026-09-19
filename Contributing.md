# Contributing

Contributions are welcome — bug fixes, framework-facing examples, docs, and tests. The canonical guide is [CONTRIBUTING.md](https://github.com/thyn-ai/algenta-sdk/blob/main/CONTRIBUTING.md); this page is the fast version. Please also read the [Code of Conduct](https://github.com/thyn-ai/algenta-sdk/blob/main/CODE_OF_CONDUCT.md).

## What you can touch

| Area | Status |
| --- | --- |
| `packages/python-sdk/` | ✅ Open — new methods, type fixes, bug fixes, tests |
| `packages/ts-sdk/` | ✅ Open — same |
| Examples / docs (incl. this wiki) | ✅ Open — corrections, new guides |
| Generated contract files | 🔒 Regenerated, not hand-edited — see below |

**Do not hand-edit** `packages/python-sdk/decision_engine/_contract.py` or `packages/ts-sdk/src/contract.ts`. They are generated from Algenta's internal API contract; CI's `contract-drift-check` blocks PRs that edit them, and their digest is part of the signed release authorization (see [Versioning & Releases](Versioning-and-Releases#the-d0-gate)). Want a new API capability? Open an issue describing it (label `capability-request`) — accepted requests are implemented against the private API and flow back out as a regenerated, released SDK update.

## Dev setup and tests

```bash
git clone https://github.com/thyn-ai/algenta-sdk
cd algenta-sdk

# Python SDK
cd packages/python-sdk
pip install -e ".[dev]"
pytest -v

# TypeScript SDK
cd packages/ts-sdk
npm ci
npm test
```

Both SDKs are plain HTTP clients over the public API — you do **not** need a running Algenta engine for most of the test suite.

## Workflow

- **Branches:** `feat/short-description`, `fix/short-description`, `docs/short-description`
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat(python-sdk): add batch simulation helper`, `fix(ts-sdk): correct retry backoff on 429`
- **PR checklist:** tests pass locally · new features have tests · docs updated if needed · no hardcoded credentials · generated contract files untouched
- **CI** runs with no secrets and no elevated permissions, so it is safe — and required — on forked PRs.

**Good first issue?** Start from the [good first issue](https://github.com/thyn-ai/algenta-sdk/labels/good%20first%20issue) label.

## Licensing and recognition

- No CLA: contributions are inbound=outbound under [Apache-2.0](https://github.com/thyn-ai/algenta-sdk/blob/main/LICENSE) per GitHub's Terms of Service §D.6.
- The project follows [all-contributors](https://allcontributors.org): maintainers comment `@all-contributors please add @user for <type>` and the bot updates the README table — docs, bug reports, and reviews count, not just code.

## Wiki etiquette

This wiki is the long-form companion to the README. When editing it:

- **Keep pages short** (under ~150 lines) and task-focused; link out to repo files for depth rather than duplicating them.
- **Code must run.** Every snippet should match the real SDK surface — check it against `packages/python-sdk` / `packages/ts-sdk` sources before saving, and update snippets whenever the API changes.
- **No marketing copy.** State what exists and what it does; link issues for what doesn't yet.
- **Link absolutely** to repo files (`https://github.com/thyn-ai/algenta-sdk/blob/main/...`) and relatively between wiki pages (`[text](Your-Page)`).
- **One page per topic**; update the [sidebar](_Sidebar) when adding or renaming pages.
- Security content follows [SECURITY.md](https://github.com/thyn-ai/algenta-sdk/blob/main/SECURITY.md) — never document an unpatched vulnerability here.

## Community

- [Discord](https://discord.gg/w8NDsph9an) · [GitHub Discussions](https://github.com/thyn-ai/algenta-sdk/discussions) · community@algenta.ai
- Project direction and maintainership → [GOVERNANCE.md](https://github.com/thyn-ai/algenta-sdk/blob/main/GOVERNANCE.md)
