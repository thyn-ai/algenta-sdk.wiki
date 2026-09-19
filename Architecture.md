# Architecture

How the SDKs are put together, and — just as important — where the open-source boundary sits.

## The 10,000-foot view

Algenta is split into an **open client plane** and a **closed engine**:

- **Open (this repo, Apache-2.0):** the Python SDK (`algenta-sdk` on PyPI, imported as `decision_engine`), the TypeScript SDK (`algenta-sdk` on npm), the generated API contract both are built from, the client/runtime wire protocols, and all examples.
- **Closed (not in this repo):** the Algenta engine itself — its Mojo compute kernels (simulation, scoring, local query execution), license issuance, and entitlement enforcement. The kernels ship as signed `algenta-runtime-native` wheels on PyPI: wheels-only, per-platform, proprietary data with no importable public API.

The SDKs are plain HTTP/gRPC clients. They hold **no license-signing keys, no entitlement logic, and no secret shared with the engine** — every entitlement claim is verified and enforced by the engine server-side. Forking or deleting checks in the SDK cannot change the execution capacity licensed to an engine.

## Execution paths

### 1. HTTPS/JSON — `AlgentaClient` (both languages)

The primary path. `AlgentaClient` (sync `AlgentaClient` / `AsyncAlgentaClient` in Python, `AlgentaClient` in TS) speaks JSON over HTTPS to the engine's versioned REST surface (`/v1/...`), hosted at `https://api.algenta.ai` by default or pointed at your own deployment with `base_url` / `baseUrl`. Auth is a Bearer API key; requests carry the engine-assigned `request_id` back for support traceability. The same surface is also exposed to MCP clients at `/mcp`.

Privacy profiles are enforced in the client: with `ALGENTA_DEPLOYMENT_MODE=self_hosted` or `air_gapped` (or `ALGENTA_DISABLE_CLOUD` set), the client **fails closed** — it refuses to resolve Algenta-owned cloud hosts rather than silently falling back to them.

### 2. gRPC — TypeScript SDK → local runtime daemon

For native-speed local execution, the TypeScript package can drive a locally running Algenta runtime daemon over gRPC (`@grpc/grpc-js`), using the checked-in [`proto/runtime.proto`](https://github.com/thyn-ai/algenta-sdk/blob/main/packages/ts-sdk/proto/runtime.proto) contract — service `algenta.runtime.v1` with `Health`, `ListModules`, `ExecuteModule`, `ExecuteQuery`, `VerifyAndExecute`, and entitlement-status RPCs. The daemon address comes from `ALGENTA_DAEMON_TCP` (default `127.0.0.1:50099`). This is how the `MojoRuntime` / `libraries()` local-catalog surface executes the compiled kernel modules (Monte Carlo, QMC/Sobol, MCMC, LHS, sensitivity, scenario, and friends).

### 3. Local runtime facades

- **TypeScript `Runtime`** (in `algenta-sdk`): one mode-aware facade — `mode: "local"` (embedded local execution, no API key), `mode: "api"` (hosted control plane), `mode: "self_hosted"`. Private modes fail closed instead of falling back to cloud.
- **Python pure-local runtime:** a *separate* package, `pip install algenta` (distinct from `algenta-sdk`), providing `Runtime()` for keyless local development; `pip install "algenta[cloud]"` adds the hosted-local path (public API key + stored device license + offline history at `~/.algenta/runtime/history.jsonl`).

Under both, the actual math runs in the engine's compiled Mojo kernels from the signed `algenta-runtime-native` wheel. The worker speaks a public, stable wire protocol — JSON frames with a 4-byte big-endian length prefix over a Unix domain socket (`launch → handshake → ping/library_execute → shutdown`) — documented and exercised end to end by the [Mojo Quickstart](Mojo-Quickstart).

## The generated contract

Two files are generated from Algenta's internal API contract and synced into this repo — never hand-edited (CI's `contract-drift-check` blocks it):

- `packages/python-sdk/decision_engine/_contract.py`
- `packages/ts-sdk/src/contract.ts`

They pin the canonical constants: `DEFAULT_BASE_URL`, endpoint paths, operator families of the governed filter contract, plan limits, API-key prefixes (`de_live_` / `de_test_`), and the 90-day `DEPRECATION_WINDOW_DAYS`.

At runtime the client also performs **contract discovery** against the connected engine: `client.get_contract()` / `client.getContract()` issues `GET /v1/meta/contract` and reads the machine-readable contract document the engine publishes. Older self-hosted nodes that still return `404` for that route are handled by a documented fallback to `GET /openapi.json`, reading the `x-primary-data-query-contract` extension. One contract, two SDKs, live-verifiable against any engine you point at.

## Device binding

On the hosted control-plane path, the SDK identifies the machine it runs on with stable device headers (`X-Algenta-Device-Id`, platform, hostname hash, SDK version) and maintains device-binding tokens (`X-Algenta-Device-Binding-Token`) returned by the engine. State is persisted under `~/.algenta/runtime/` (override with `ALGENTA_RUNTIME_DIR`) — including `hosted_device_binding_tokens.json`. Device registration, listing (`list_devices`), and revocation (`revoke_device`) are ordinary SDK calls.

## License & license-cache model (high level)

- License issuance and entitlement enforcement live entirely in the closed engine and its control plane. The SDK is a courier, not a gatekeeper.
- On the hosted-local path, the engine issues a **device license** that is stored locally (under `~/.algenta/runtime/`), enabling offline local execution and the append-only local history ledger — see the [local-runtime example](https://github.com/thyn-ai/algenta-sdk/tree/main/examples/local-runtime).
- Local/offline license verification is signature-based. Current `main` accepts RS256 signatures verified against public keys supplied via the environment (`ALGENTA_LOCAL_LICENSE_PUBLIC_KEY` / `ALGENTA_LICENSE_PUBLIC_KEY`, or the `_FILE` variants); **no verification key is embedded in the SDK**, and the legacy symmetric dev-license path has been removed (see [CHANGELOG](https://github.com/thyn-ai/algenta-sdk/blob/main/CHANGELOG.md)).
- Paid licenses expand local execution and governance capacity; Algenta does not require hosted inference or telemetry for execution and does not charge per SDK call.

## The open/closed boundary, honestly

| Open, Apache-2.0 | Closed / proprietary |
| --- | --- |
| Both SDKs and their tests | The Algenta engine |
| The generated contract + runtime wire protocols | Mojo compute kernels (shipped only as signed `algenta-runtime-native` wheels) |
| Examples, incl. the Mojo FFI quickstart | License issuance / activation infrastructure |
| [thyn-ai/algenta-integrations](https://github.com/thyn-ai/algenta-integrations), [thyn-ai/mojo-kernels](https://github.com/thyn-ai/mojo-kernels) | Hosted control plane internals |

Signed wheels carry a `manifest.json` with SHA-256 hashes of every artifact plus a detached `manifest.sig`; the `algenta` package verifies the signature against its embedded trust anchor **before executing the runtime — fail-closed**. Verification story: [Security](Security#supply-chain-verification).

## Where next

- [Governance Profiles & Receipts](Governance-Profiles-and-Receipts) — what the engine enforces on every consequential call
- [Error Handling](Error-Handling) — how failures from each path surface
- [Versioning & Releases](Versioning-and-Releases) — how signed releases are produced
