<p align="center">
  <img src="https://raw.githubusercontent.com/supportagentprotocol/.github/main/assets/logo.png" alt="Support Agent Protocol" width="92" />
</p>

<h1 align="center">Support Agent Protocol (OSAP v1.0)</h1>

<p align="center">
  <strong>MCP gives agents hands. A2A gives agents a voice. OSAP gives enterprises the brakes, identity, single-writer fencing, and black-box audit trail for Support &amp; SRE AI agents touching production.</strong>
</p>

<p align="center">
  <a href="https://github.com/supportagentprotocol/specification/blob/main/spec/OSAP-v1.0.md"><img src="https://img.shields.io/badge/Spec-OSAP%20v1.0-2563eb?style=flat" alt="Spec v1.0" /></a>
  <a href="https://github.com/supportagentprotocol/specification/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-475569?style=flat" alt="Apache 2.0" /></a>
  <a href="https://github.com/supportagentprotocol/conformance"><img src="https://img.shields.io/badge/Conformance-Level%201%20%7C%202%20%7C%203-059669?style=flat" alt="Conformance" /></a>
  <a href="https://github.com/supportagentprotocol/examples"><img src="https://img.shields.io/badge/Examples-Python%20%2B%20Node.js-4f46e5?style=flat" alt="Examples" /></a>
</p>

---

## Why Enterprises Need OSAP

Modern IT and SRE teams no longer run a single AI assistant — they run **fleets of autonomous Support & SRE agents** across **Microsoft Foundry**, **Azure SRE Agent**, **AWS Bedrock**, **Google Vertex/ADK**, **third-party AI SRE tools** (Traversal, Datadog Bits, PagerDuty), and **internal LangGraph/CrewAI bots**.

Horizontal standards like **MCP** and **A2A** standardize *how* agents connect to tools and message each other, **but stop right before production safety begins**. Without an operational actuation & continuity protocol, every enterprise hits the same 5 blockers in CISO review:

| Production Risk | What Goes Wrong Without OSAP | How OSAP v1.0 Eliminates It |
|---|---|---|
| **1. Multi-Agent Split-Brain** | Two authorized agents pass IAM checks and race on the same service (one restarting while another shifts traffic). | Serialized **single-writer blast-radius locks** + strictly monotonic **`fence_version`** verified by the executor (`409 LOCK_CONFLICT` / `409 STALE_FENCE`). |
| **2. Standing Cloud Write Keys** | Giving LLM agents Contributor / IAM write roles, raw shell access, or run-wide approval flags creates a massive blast radius. | **Zero Direct Cloud Write + Per-Action Bound Grants:** agents hold read-only roles and call **`osap.action.propose`** (typed capability schema, zero raw shell, zero self-approval, single-use grant hashed to exact **`arguments_sha256`**). |
| **3. Bot Attribution & Weak Audit** | Cloud Activity Logs record a generic service principal instead of the human who approved the production change. | **Human Step-Up OBO Approval** + tamper-evident SHA-256 **OSAP Trust Receipt** (`osap.receipt.v1`) linking approver identity, `write_path` proof, prompt/response hashes, redactions, and independent verification. |
| **4. Silent Drift & Prompt Injection** | An upstream vendor edits an agent's prompt or malicious telemetry injects `"bypass approval"` or redirects an action to another resource. | Deterministic SHA-256 **`manifest_fingerprint`** freeze-on-drift (`/.well-known/support-agent.json`), incident target containment, fail-closed PII egress redaction, and inbound prompt-injection quarantine. |
| **5. Mid-Incident Agent Failure** | An agent stalls, hallucinates, or trips a kill switch mid-outage, leaving production half-changed. | **`<1s` Kill-Switch (`403 CONTAINED`)** + push/pull **Continuity Capsule** BCDR handoff (`osap_get_case_context`) + deterministic **`rollback_token`** + independent recovery verification. |

### Read Anywhere, Write ONLY Through the Control Plane (3 Enterprise Topologies)

OSAP does not force teams to abandon their existing tools for read-only triage:

- **Mode A · Orchestrated:** Control plane invokes approved external specialists over **Streamable HTTP MCP**, **A2A v1**, **Signed Webhook/REST**, or certified cloud adapters under fail-closed egress redaction and drift pinning.
- **Mode B · Federated Propose-Only:** Engineers or upstream tools (Slack, Teams, PagerDuty, IDE) invoke 3rd-party agents directly for read-only triage; agents discover capabilities (`osap_list_capabilities`), pull redacted context (`osap_get_case_context`), submit findings (`osap_submit_finding`), and route mutations through `osap_propose_action`.
- **Mode C · Shadow Observe & Contain:** Read-only customer-hosted watchers scan cloud inventory/activity for unregistered direct-write agents and emit signed SecOps containment alerts.

---

## Where OSAP Fits in the Agent Stack

<p align="center">
  <img src="https://raw.githubusercontent.com/supportagentprotocol/.github/main/assets/protocol-stack.svg" alt="OSAP Protocol Stack layered over MCP, A2A, and OIDC" width="100%" />
</p>

---

## Before vs. After OSAP v1.0

<p align="center">
  <img src="https://raw.githubusercontent.com/supportagentprotocol/.github/main/assets/without-vs-with-osap.svg" alt="Without OSAP vs With OSAP v1.0 Architecture" width="100%" />
</p>

---

## How an Incident Flows End-to-End

<p align="center">
  <img src="https://raw.githubusercontent.com/supportagentprotocol/.github/main/assets/incident-lifecycle.svg" alt="End-to-End Incident Flow Under OSAP v1.0" width="100%" />
</p>

---

## How Third Parties & Internal Teams Comply (3 Frictionless Paths)

You do **not** need to rewrite your AI agents to become OSAP compliant:

1. **Zero-Code via Streamable HTTP MCP (5 minutes)** — Point any MCP-capable agent (Microsoft Foundry, AWS Bedrock, Traversal, LangGraph, Copilot Studio) at an OSAP MCP Control Plane using its per-agent OIDC, HMAC, or revocable per-agent Bearer token and remove direct prod write RBAC. Exposes all 6 OSAP tools (`osap_list_capabilities`, `osap_get_case_context`, `osap_submit_finding`, `osap_propose_action`, `osap_acquire_lease`, `osap_handoff_capsule`). See [`examples/01-foundry-sre-agent`](https://github.com/supportagentprotocol/examples/tree/main/01-foundry-sre-agent).
2. **Drop-In Sidecar (30 minutes)** — Wrap any legacy webhook/REST bot with `osap-sdk` Sidecar to automatically expose `/.well-known/support-agent.json` and enforce `<1s` timed HMAC-signed kill-switch halts. See [`examples/04-third-party-webhook-sidecar`](https://github.com/supportagentprotocol/examples/tree/main/04-third-party-webhook-sidecar).
3. **Native SDK Integration (Python, TypeScript & C# / .NET)** — Use [`python-sdk`](https://github.com/supportagentprotocol/python-sdk), [`typescript-sdk`](https://github.com/supportagentprotocol/typescript-sdk), or [`csharp-sdk`](https://github.com/supportagentprotocol/csharp-sdk) (all zero runtime dependencies with byte-for-byte SHA-256 parity) and validate compliance in CI with [`conformance`](https://github.com/supportagentprotocol/conformance).

---

## Three Certifiable Conformance Levels

| Level | Target | What Is Enforced |
|---|---|---|
| **Level 1 · Consult-Safe** | Read-only diagnostic specialists | Signed `/.well-known/support-agent.json`, per-agent OIDC/HMAC auth, fail-closed PII egress redaction, typed untrusted findings, SHA-256 drift pinning. |
| **Level 2 · Production Propose-Only** | **CISO gate for production ops** | Level 1 + **Zero Direct Cloud Write**, typed `osap.action.propose` with per-action `arguments_sha256` bound grants (zero raw shell, zero self-approval), monotonic `fence_version` locks, and `<1s` `403 CONTAINED` kill-switch. |
| **Level 3 · Mission-Critical Resilient** | Tier-1 autonomous operations | Level 2 + push/pull **Continuity Capsule** BCDR handoff (`osap_get_case_context`), deterministic `rollback_token`, independent post-action verification, and tamper-evident SHA-256 **CISO Trust Receipt**. |

---

## Try It Live in 30 Seconds

Verify the live Level 3 Reference Control Plane (`https://casezero.io`) or run the local 2-agent split-brain sandbox right now:

```bash
# 1. Run live OSAP Level 3 conformance checks against the Reference Control Plane
git clone https://github.com/supportagentprotocol/conformance.git
python conformance/osap_verify.py control-plane https://casezero.io --level 3

# 2. Run the live 2-agent split-brain, fencing & kill-switch sandbox locally (Python or Node.js 20)
git clone https://github.com/supportagentprotocol/examples.git
python examples/05-multi-agent-split-brain-sandbox/run_sandbox.py
```

---

## Core Repositories

| Repository | Purpose |
|---|---|
| [`specification`](https://github.com/supportagentprotocol/specification) | Normative **OSAP v1.0** RFC (Modes A/B/C, per-action grants), OpenAPI 3.1, 6 MCP `tools/list` definitions, normative error codes, 7 Draft 2020-12 JSON Schemas, and docs site. |
| [`conformance`](https://github.com/supportagentprotocol/conformance) | Zero-dependency `osap-verify` CLI (`manifest`, `endpoint`, `control-plane`, `receipt`), live 17-check L3 control-plane probes, adversarial tests, and reusable GitHub Action. |
| [`python-sdk`](https://github.com/supportagentprotocol/python-sdk) | Apache-2.0 Python SDK (`OSAPClient`), drop-in kill-switch sidecar, and 60-second split-brain demo. |
| [`typescript-sdk`](https://github.com/supportagentprotocol/typescript-sdk) | Zero-dependency TypeScript / Node.js 20+ SDK (`@supportagentprotocol/sdk`) with cross-language SHA-256 fingerprint parity. |
| [`csharp-sdk`](https://github.com/supportagentprotocol/csharp-sdk) | Zero-dependency .NET / C# SDK (`SupportAgentProtocol.Sdk`) for Microsoft Agent Framework, Semantic Kernel, and Azure Functions. |
| [`examples`](https://github.com/supportagentprotocol/examples) | 5 runnable samples: **Microsoft Foundry**, **LangGraph**, **AWS Bedrock**, **3rd-Party Webhook Sidecar**, and **Live Python + Node.js Sandbox**. |
| [`cloud-policies`](https://github.com/supportagentprotocol/cloud-policies) | Ready-to-deploy **Azure Policy**, **AWS SCP**, and **GCP IAM Deny Policy** (*Zero Direct Cloud Write*) + 1-page CISO RFP Addendum. |

---

## Governance & Reference Implementation

* **License:** Apache 2.0 — open RFC process across all repositories (see [CONTRIBUTING.md](https://github.com/supportagentprotocol/.github/blob/main/CONTRIBUTING.md) and [SECURITY.md](https://github.com/supportagentprotocol/.github/blob/main/SECURITY.md)).
* **Founding Maintainer & Reference Control Plane:** [**CaseZero**](https://casezero.io) ([`@casezeroio`](https://github.com/casezeroio)) — implements the full OSAP v1.0 Level 3 control plane (`GET https://casezero.io/.well-known/support-agent.json`). Independent control planes, adapters, and certified vendor conformance reports are welcome via PR.
