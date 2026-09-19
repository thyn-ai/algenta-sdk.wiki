# Governance Profiles & Receipts

The reason Algenta exists: **what a model is allowed to do is decided by the engine and your operator policy — never by prompt wording or client-side convention.** This page covers the three mechanisms: tool profiles, execution receipts, and approvals.

## Tool profiles: observe → govern → execute → full

The four profiles are defined once in the [integration tool contract](https://github.com/thyn-ai/algenta-integrations/blob/main/contracts/integration-tool-contract.json) (single source of truth, parity-tested in every framework package of [thyn-ai/algenta-integrations](https://github.com/thyn-ai/algenta-integrations)) and decide **which tools a model can even see**:

| Profile | Adds | Notes |
| --- | --- | --- |
| `observe` | `get_contract`, `query_data`, `simulate`, `recommend` | **Default.** Read-only situational awareness. |
| `govern` | + `plan_decision`, `log_decision` | Propose and record decisions; never executes anything. |
| `execute` | + `execute_decision` | Real-world execution, gated server-side (see below). Must not be a default. |
| `full` | Everything the connected engine advertises | Opt-in complete registry — admin/ops tooling, never a model-facing default. |

Profiles form a strict ladder (`observe ⊆ govern ⊆ execute ⊆ full`). A tool filtered out by the profile is not merely undocumented — the model has no way to learn it exists.

The `execute` tier additionally requires **all** of: explicit server-side enablement by the engine operator for that API key/role (an integration cannot turn it on), a passing role/permission check, and a `decision_id` from an already-logged decision. The break-glass fields `force` and `override_safety` are operator-only and **never model-facing, in any profile**.

## Execution receipts

`execute_decision` is fully synchronous on the engine: a call either returns a typed receipt or is denied **in the same call**, naming exactly one of three policy gates:

| Gate | Meaning | Operator-only bypass |
| --- | --- | --- |
| `idempotency` | Decision already delivered | `force=true` |
| `confidence` | Below the org's `min_confidence` | `override_safety=true` |
| `risk_floor` | `risk_p5` below the org's floor | `override_safety=true` |

There is no asynchronous "pending approval" state on this tool — a denial is a `409` with the gate named in the error code. A successful call returns the receipt:

```json
{
  "decision_id": "dec_123",
  "webhook_url": "https://hooks.example.com/algenta",
  "execution_status": "delivered",
  "response_code": 200,
  "executed_at": "2026-01-01T00:00:00Z",
  "policy_snapshot_id": "pol_123",
  "schema_snapshot_id": "sch_123",
  "manifest_version": "1.0.0",
  "payload_summary": {"action": "ship_it"},
  "safety_overridden": false
}
```

The receipt pins the **policy snapshot** and **schema snapshot** the execution ran under — so "under which rules did this happen?" is a lookup, not an argument. The same snapshot IDs thread through agent runs, checkpoints, telemetry, and the audit log (`get_audit_logs(...)` filters on them), and `list_execution_policy_snapshots()` enumerates the policy versions. The org's live policy (`min_confidence`, `require_calibration`, `allow_reexecution`) is readable and updatable via `get_execution_policy()` / `update_execution_policy(...)`.

## End to end: log → execute → receipt (Python)

```python
from decision_engine import AlgentaClient, DecisionEngineError

client = AlgentaClient()  # ALGENTA_API_KEY, https://api.algenta.ai

# 1. Record the decision first — execute_decision may not originate unlogged actions.
decision = client.log_decision(
    {
        "chosen_action": "ship_it",
        "expected_value": 0.83,
        "risk_p5": -0.02,
        "confidence": 0.91,
        "rationale": "release 2026.09 clears the org risk floor",
    }
)

# 2. Execute it. Synchronous: receipt, or a 409 naming the gate.
try:
    receipt = client.execute_decision(
        decision.id,
        webhook_url="https://hooks.example.com/algenta",
        timeout_seconds=10.0,
    )
except DecisionEngineError as exc:
    # exc.status_code == 409; exc.error_code names the gate
    print(f"denied by gate: {exc.error_code} (request {exc.request_id})")
else:
    print(receipt.execution_status, receipt.policy_snapshot_id, receipt.schema_snapshot_id)

# 3. Close the loop when the real-world outcome is known.
client.record_outcome(decision.id, actual_outcome=0.91, outcome_notes="shipped cleanly")
```

TypeScript is the same shape — `client.logDecision(...)`, `client.executeDecision(decisionId, { webhook_url, timeout_seconds })`, typed `ExecutionReceipt` results.

## Approvals (human-in-the-loop agent runs)

Agent runs carry an explicit approval mode. With `approval_mode="manual"`, a run that needs a consequential step stops at `requires_approval` until an operator approves it:

```python
run = client.create_agent_run(
    task="Investigate the checkout incident and propose a remediation.",
    approval_mode="manual",   # engine pauses before consequential steps
    max_steps=10,
)

if run.status == "requires_approval":
    approved = client.approve_agent_run(run.run_id)   # operator decision, server-enforced
```

Every run also records `policy_snapshot_id` / `schema_snapshot_id` / `manifest_version`, a `request_hash`, checkpoints (`list_agent_run_checkpoints`, `replay_agent_run`, `fork_agent_run`), mission events, and telemetry — full replay lineage for audit.

Separately, the engine implements a plan-hash + single-use-nonce human-approval system over decision cases → analysis runs → decision plans (`propose → approve → execute`; executing an unapproved plan is refused with `409 plan_not_approved`). It is deliberately **not** exposed as a model-facing MCP tool — humans operate it, models never see it.

## Where next

- [Examples](Examples) — runnable governed flows
- [Error Handling](Error-Handling) — the `409` denial surface in the exception taxonomy
- [thyn-ai/algenta-integrations](https://github.com/thyn-ai/algenta-integrations) — profiles enforced inside LangChain, LlamaIndex, pydantic-ai, n8n, …
