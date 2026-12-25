<p align="center">
  <img src="https://raw.githubusercontent.com/supportagentprotocol/.github/main/assets/logo.png" alt="Support Agent Protocol" width="92" />
</p>

<h1 align="center">Support Agent Protocol (OSAP v1.1)</h1>

<p align="center">
  <strong>MCP gives agents hands. A2A gives agents a voice. OSAP defines the open agent-side wire contract for per-agent identity, propose-only actions, single-writer leases, and kill-switch compliance in production.</strong>
</p>

<p align="center">
  <a href="https://github.com/supportagentprotocol/specification/blob/main/spec/OSAP-v1.1.md"><img src="https://img.shields.io/badge/Spec-OSAP%20v1.1-2563eb?style=flat" alt="Spec v1.1" /></a>
  <a href="https://github.com/supportagentprotocol/specification/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-475569?style=flat" alt="Apache 2.0" /></a>
  <a href="https://github.com/supportagentprotocol/conformance"><img src="https://img.shields.io/badge/Conformance-Level%201%20%7C%202%20%7C%203-059669?style=flat" alt="Conformance" /></a>
  <a href="https://github.com/supportagentprotocol/examples"><img src="https://img.shields.io/badge/Examples-Agent%20SDKs-4f46e5?style=flat" alt="Examples" /></a>
</p>

---

## Why Enterprises Need OSAP

Modern IT and SRE teams run **heterogeneous fleets of Support & SRE agents** across **Microsoft Foundry**, **Azure SRE Agent**, **AWS Bedrock**, **Google Vertex/ADK**, third-party AI SRE tools, and internal LangGraph/CrewAI bots.

Horizontal standards like **MCP** and **A2A** standardize *how* agents call tools and exchange messages. **OSAP v1.0** defines the **agent-facing safety contract** layered on top so any agent can plug into an enterprise governance control plane without custom glue:

| Operational Risk | What Goes Wrong Without OSAP | How the OSAP v1.0 Wire Contract Addresses It |
|---|---|---|
| **1. Multi-Agent Collisions** | Multiple agents pass IAM checks and act on the same service concurrently. | Serialized **single-writer leases** + monotonic **`fence_version`** (`409 LOCK_CONFLICT` / `409 STALE_FENCE`). |
| **2. Standing Cloud Write Keys** | Giving LLM agents Contributor / IAM write roles or raw shell access expands blast radius. | **Zero Direct Cloud Write:** agents declare `write_posture: "zero_direct_write"` and submit typed **`osap.action.propose`** payloads (`self_approval_permitted: false`, `403 RAW_SHELL_FORBIDDEN`). |
| **3. Shared-Key Impersonation** | Bots authenticate with shared API keys and have no verifiable identity or resource boundary. | Per-agent OIDC, revocable per-agent Bearer token, or timed **`X-OSAP-*` HMAC** + explicit `allowed_resources` (`403 IDENTITY_OR_SCOPE_DENIED`). |
| **4. Silent Upstream Drift** | An agent's version, endpoint, or capabilities change without security review. | Deterministic SHA-256 **`manifest_fingerprint`** served at `GET /.well-known/support-agent.json` (`403 EXTERNAL_AGENT_DRIFT_FROZEN`). |
| **5. Unstoppable Runaway Agents** | A misbehaving or stalled agent keeps retrying mid-incident. | Mandatory **`<1s` Kill-Switch halt (`403 CONTAINED`)** + optional Level 3 **Continuity Capsule** handoff (`osap.capsule.handoff`) and tamper-evident **`osap.receipt.v1`** audit receipts. |

---

## New in v1.1: One Approved Change, Without Standing Access

Many agents have good tools of their own. With a **permit**, such an agent can make an approved change itself:

1. It asks for one change with `osap_propose_action`. It has no write access.
2. A person approves. The agent's access opens for this one change and a few minutes.
3. The agent makes the change and calls `osap_report_done`. Its access closes at once.
4. The control plane compares the cloud's own log with what was approved. An agent that did more is stopped.

v1.0 agents stay compliant. [Read what v1.1 adds](https://github.com/supportagentprotocol/specification/blob/main/spec/OSAP-v1.1.md).

---

## Where OSAP Fits in the Agent Stack

<p align="center">
  <img src="https://raw.githubusercontent.com/supportagentprotocol/.github/main/assets/protocol-stack.svg" alt="OSAP Protocol Stack layered over MCP, A2A, and OIDC" width="100%" />
</p>

---

## Agent-to-Control-Plane Wire Boundary

<p align="center">
  <img src="https://raw.githubusercontent.com/supportagentprotocol/.github/main/assets/agent-wire-boundary.svg" alt="OSAP v1.0 Agent-to-Control-Plane Wire Boundary" width="100%" />
</p>

---

## How Agents Comply (3 Lightweight Paths)

You do **not** need to rewrite your AI agents to become OSAP compliant:

1. **Zero-Code via Streamable HTTP MCP (5 minutes)** — Point any MCP-capable agent (Microsoft Foundry, AWS Bedrock, LangGraph, Copilot Studio, or 3rd-party SREs) at an OSAP Control Plane using a per-agent credential and remove direct prod write RBAC. Exposes the canonical agent MCP tools (`osap_list_capabilities`, `osap_submit_finding`, `osap_propose_action`, `osap_acquire_lease`, `osap_handoff_capsule`, and for permits `osap_permit_status`, `osap_report_done`). See [`examples/01-foundry-sre-agent`](https://github.com/supportagentprotocol/examples/tree/main/01-foundry-sre-agent).
2. **Drop-In Sidecar (30 minutes)** — Wrap any legacy webhook/REST bot with `osap-sdk` Sidecar to expose `/.well-known/support-agent.json` and enforce `<1s` timed HMAC kill-switch halts. See [`examples/04-third-party-webhook-sidecar`](https://github.com/supportagentprotocol/examples/tree/main/04-third-party-webhook-sidecar).
3. **Native SDK Integration (Python, TypeScript & C# / .NET)** — Use [`python-sdk`](https://github.com/supportagentprotocol/python-sdk), [`typescript-sdk`](https://github.com/supportagentprotocol/typescript-sdk), or [`csharp-sdk`](https://github.com/supportagentprotocol/csharp-sdk) (zero runtime dependencies, byte-for-byte SHA-256 fingerprint parity) and validate compliance in CI with [`conformance`](https://github.com/supportagentprotocol/conformance).

---

## Three Certifiable Conformance Levels

| Level | Target | Agent Wire Requirements |
|---|---|---|
| **Level 1 · Consult-Safe** | Read-only diagnostic specialists | `/.well-known/support-agent.json` manifest, SHA-256 `manifest_fingerprint`, per-agent auth, HTTPS/SSRF rules, typed untrusted findings. |
| **Level 2 · Production Propose-Only** | **Production agent gate** | Level 1 + `zero_direct_write`, typed `osap.action.propose` (zero raw shell, zero self-approval), monotonic `fence_version` leases, and `<1s` `403 CONTAINED` halt. |
| **Level 3 · Resilient Continuity** | High-availability agents | Level 2 + mid-incident **Continuity Capsule** handoff (`osap.capsule.handoff`) and `osap.receipt.v1` tamper-evident audit receipt verification. |

---

## Verify Conformance in 15 Seconds

```bash
git clone https://github.com/supportagentprotocol/conformance.git
python conformance/osap_verify.py manifest conformance/sample-manifest.json --level 3
python conformance/osap_verify.py control-plane https://casezero.io --level 3
```

---

## Core Repositories

| Repository | Purpose |
|---|---|
| [`specification`](https://github.com/supportagentprotocol/specification) | Normative **OSAP v1.1** agent wire spec, OpenAPI 3.1, 7 MCP `tools/list` definitions, normative error codes, 7 Draft 2020-12 JSON Schemas, and docs site. |
| [`conformance`](https://github.com/supportagentprotocol/conformance) | Zero-dependency `osap-verify` CLI (`manifest`, `endpoint`, `control-plane`, `receipt`, `permit`), unit tests, and reusable GitHub Action. |
| [`python-sdk`](https://github.com/supportagentprotocol/python-sdk) | Zero-dependency Apache-2.0 Python client SDK (`OSAPClient`) and drop-in timed-HMAC kill-switch sidecar. |
| [`typescript-sdk`](https://github.com/supportagentprotocol/typescript-sdk) | Zero-dependency TypeScript / Node.js 20+ client SDK (`@supportagentprotocol/sdk`) with cross-language SHA-256 parity. |
| [`csharp-sdk`](https://github.com/supportagentprotocol/csharp-sdk) | Zero-dependency .NET / C# client SDK (`SupportAgentProtocol.Sdk`) for Microsoft Agent Framework, Semantic Kernel, and Azure Functions. |
| [`examples`](https://github.com/supportagentprotocol/examples) | 4 runnable agent-side samples: **Microsoft Foundry**, **LangGraph**, **AWS Bedrock**, and **3rd-Party Webhook Sidecar**. |

---

## Governance & Reference Implementation

* **License:** Apache 2.0 — open RFC process across all repositories (see [CONTRIBUTING.md](https://github.com/supportagentprotocol/.github/blob/main/CONTRIBUTING.md) and [SECURITY.md](https://github.com/supportagentprotocol/.github/blob/main/SECURITY.md)).
* **Founding Maintainer & Reference Control Plane:** [**CaseZero**](https://casezero.io) ([`@casezeroio`](https://github.com/casezeroio)) — implements the OSAP v1.0 Level 3 Reference Control Plane (`GET https://casezero.io/.well-known/support-agent.json`). Independent control planes, agents, and conformance reports are welcome via PR.
