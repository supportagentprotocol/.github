<p align="center">
  <img src="../assets/logo.png" alt="Support Agent Protocol" width="84" />
</p>

<h1 align="center">Support Agent Protocol (OSAP)</h1>

<p align="center">
  <strong>An open protocol that enables safe actuation, single-writer fencing, and incident continuity for enterprise Support &amp; SRE AI agents.</strong>
</p>

<p align="center">
  Layered cleanly over <strong>MCP</strong>, <strong>A2A v1.0</strong>, <strong>OIDC Workload Identity</strong>, and <strong>NIST AI 100-2 E2025</strong>.
</p>

---

### Core Repositories

| Repository | Purpose |
|---|---|
| [`specification`](https://github.com/supportagentprotocol/specification) | Normative **OSAP v1.0** specification, OpenAPI 3.1, MCP tool definitions, Draft 2020-12 JSON Schemas, and docs site (`supportagentprotocol.io`). |
| [`conformance`](https://github.com/supportagentprotocol/conformance) | Zero-dependency `osap-verify` CLI, live control-plane/agent adversarial suite, and reusable GitHub Action. |
| [`python-sdk`](https://github.com/supportagentprotocol/python-sdk) | Apache-2.0 Python SDK (`OSAPClient`), drop-in kill-switch sidecar, 60-second runnable split-brain demo, and 5-minute MCP zero-code guide. |
| [`typescript-sdk`](https://github.com/supportagentprotocol/typescript-sdk) | Zero-dependency TypeScript / Node.js 20+ SDK (`@supportagentprotocol/sdk`) with cross-language SHA-256 fingerprint parity. |
| [`examples`](https://github.com/supportagentprotocol/examples) | 5 runnable, zero-dependency samples: **Microsoft Foundry**, **LangGraph**, **AWS Bedrock**, **3rd-Party Webhook Sidecar**, and a **Live Python + Node.js Split-Brain Sandbox**. |
| [`cloud-policies`](https://github.com/supportagentprotocol/cloud-policies) | Ready-to-deploy **Azure Policy**, **AWS SCP**, and **GCP IAM Deny Policy** ("Zero Direct Cloud Write") guardrails + 1-page CISO RFP Addendum. |

---

### Conformance Levels

* **Level 1 — Consult-Safe (Read-Only):** Signed `/.well-known/support-agent.json` manifest, per-agent OIDC/HMAC identity, fail-closed PII egress redaction, typed untrusted findings, and SHA-256 drift fingerprinting.
* **Level 2 — Production Propose-Only (CISO Gate):** Level 1 + **Zero Direct Cloud Write**, `osap.action.propose` (zero raw shell, zero self-approval), monotonic `fence_version` single-writer leasing, and `<1s` `403 CONTAINED` kill-switch compliance.
* **Level 3 — Mission-Critical Resilient:** Level 2 + mid-incident **Continuity Capsule** BCDR handoff, deterministic `rollback_token`, independent post-action verification, and signed **CISO Trust Receipt**.

---

### Governance & Founding Reference Implementation

* **License:** Apache 2.0 — open RFC process across all repositories (see [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md)).
* **Founding Maintainer & Reference Control Plane:** [**CaseZero**](https://casezero.io) ([`@casezeroio`](https://github.com/casezeroio)) — implements the full OSAP v1.0 Level 3 control plane. Independent implementations, adapters, and vendor conformance reports are welcome.
