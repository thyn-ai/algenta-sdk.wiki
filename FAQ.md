# FAQ

## Why is the Python import `decision_engine`, not `algenta`?

The SDK was renamed to Algenta partway through its history. The PyPI package is `algenta-sdk`, but the importable module remains `decision_engine` so existing code keeps working:

```python
from decision_engine import AlgentaClient  # correct, even though you pip-installed algenta-sdk
```

The published contract guarantees a 90-day deprecation window (`DEPRECATION_WINDOW_DAYS`) before any legacy name is removed.

## What is `CodnaClient`?

A legacy alias from the same rename. `CodnaClient` (and `AsyncCodnaClient` in Python) remain exported as aliases of `AlgentaClient` in both SDKs. Existing code doesn't need to change; use `AlgentaClient` in new code.

## Which environment variables does the SDK read?

| Variable | Purpose |
| --- | --- |
| `ALGENTA_API_KEY` | API key (canonical). Live keys: `de_live_…`, test keys: `de_test_…`. |
| `ALGENTA_BASE_URL` | Engine endpoint override (canonical). |
| `DE_API_KEY`, `DE_BASE_URL`, `ALGENTA_API_URL` | Legacy equivalents, still accepted. |
| `ALGENTA_DEPLOYMENT_MODE` | `saas` (default), `self_hosted`, or `air_gapped` — the private modes fail closed against Algenta-owned cloud hosts. |
| `ALGENTA_DISABLE_CLOUD` | Boolean-style; same fail-closed effect as the private modes. |
| `ALGENTA_RUNTIME_DIR` | Override for the local runtime state dir (default `~/.algenta/runtime`). |
| `ALGENTA_RUNTIME_LIB` | Absolute path to an `algenta-runtime-worker` executable (see [Mojo Quickstart](Mojo-Quickstart)). |
| `ALGENTA_DAEMON_TCP` | Local gRPC runtime daemon address (TS SDK; default `127.0.0.1:50099`). |
| `ALGENTA_LICENSE_PUBLIC_KEY` / `ALGENTA_LOCAL_LICENSE_PUBLIC_KEY` (+ `_FILE` variants) | RS256 public keys for local/offline license verification — never embedded in the SDK. |

## Is Windows supported?

The SDKs themselves are plain HTTP clients and run anywhere Python 3.10+ / Node.js 18+ does, Windows included. What has **no** Windows build is the signed native runtime (`algenta-runtime-native` wheels): published only for macOS on Apple Silicon (macOS 14+) and Linux x86_64 with glibc ≥ 2.35. That affects embedded local execution and the [Mojo Quickstart](Mojo-Quickstart), not normal hosted or self-hosted HTTP usage.

## Can I use Algenta offline / air-gapped?

Yes — that's what the private deployment profiles are for. Run your own engine, set `ALGENTA_DEPLOYMENT_MODE=air_gapped` (or `self_hosted`), and point `base_url` at it; the client then fails closed rather than ever touching Algenta's cloud. For fully local development, the pure-local Python runtime (`pip install algenta`, then `Runtime()`) needs no API key at all, and the hosted-local path stores a device license enabling offline execution with local history at `~/.algenta/runtime/history.jsonl`. Algenta does not require hosted inference or telemetry for execution.

## Do I need a license key to use the SDK?

No. Against the hosted API you need only an API key. Paid licenses expand **local execution and governance capacity** rather than charging per SDK call, and license enforcement happens entirely engine-side — the SDK holds no license-signing keys and no entitlement logic. Local/offline license verification is signature-based, with public keys supplied via the environment (see the variable table above).

## `algenta` vs `algenta-sdk` on PyPI — which do I install?

- `algenta-sdk` → the client SDK documented in this wiki (import name `decision_engine`).
- `algenta` → the separate pure-local runtime package (`from algenta import Runtime`), with a `[cloud]` extra for the hosted-local path. Most users talking to a hosted or self-hosted engine want `algenta-sdk`. TypeScript has a single package, `algenta-sdk` on npm, which includes the `Runtime` facade.

## Is the engine open source?

No. The engine and its Mojo compute kernels are proprietary and ship only as signed `algenta-runtime-native` wheels. What **is** open (Apache-2.0): both SDKs, the generated API contract, the client/runtime wire protocols, all examples, [thyn-ai/algenta-integrations](https://github.com/thyn-ai/algenta-integrations), and [thyn-ai/mojo-kernels](https://github.com/thyn-ai/mojo-kernels) (separate, clean-room Mojo kernels you can read and vendor). Details: [Architecture → The open/closed boundary](Architecture#the-openclosed-boundary-honestly).

## How do I verify a release or wheel is authentic?

SDK releases: every GitHub Release asset carries a keyless Sigstore bundle and SLSA provenance; copy-paste verify commands are in [Versioning & Releases](Versioning-and-Releases#verifying-a-downloaded-release). Native runtime wheels: the Python client verifies `manifest.sig` and every artifact hash against an embedded trust anchor before executing — fail-closed. See [Security → Supply-chain verification](Security#supply-chain-verification).

## Where are the LangChain / LlamaIndex / n8n / MCP integrations?

In the companion repo [thyn-ai/algenta-integrations](https://github.com/thyn-ai/algenta-integrations) — ten published packages (eight PyPI, two npm), each with its own quickstart and a shared, parity-tested [tool-profile contract](https://github.com/thyn-ai/algenta-integrations/blob/main/contracts/integration-tool-contract.json). Note they are **self-hosted-first by design**: they never default to the hosted API.

## My question isn't here

- [GitHub Discussions](https://github.com/thyn-ai/algenta-sdk/discussions) for questions and design discussion
- [GitHub Issues](https://github.com/thyn-ai/algenta-sdk/issues) for bugs (`bug` label) and capability requests
- [docs.algenta.ai](https://docs.algenta.ai) for product documentation, [Discord](https://discord.gg/w8NDsph9an) for chat
