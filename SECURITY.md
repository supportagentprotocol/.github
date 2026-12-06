# Security Policy

## Threat Model Summary

OSAP v1.0 is explicitly designed to mitigate the following production agentic threat classes (aligned with **NIST AI 100-2 E2025** and **OWASP Agentic Top 10**):

1. **Cross-Agent Impersonation / Confused Deputy:** Mitigated via per-agent OIDC workload identity or per-agent HMAC + timestamp + nonce with strict `authenticated_caller == agent_key` enforcement.
2. **Unauthorized Production Mutation / Raw Shell Escalation:** Mitigated via Zero Direct Cloud Write + propose-only typed capability schemas + zero self-approval (`self_approval_permitted: false`).
3. **Multi-Agent Split-Brain Collisions:** Mitigated via serialized single-writer blast-radius leases and strictly monotonic `fence_version` semantics (`409 LOCK_CONFLICT` / `409 STALE_FENCE`).
4. **Indirect Prompt Injection via External Agent Outputs:** Mitigated via typed finding envelopes and explicit untrusted-data handling (`403 PROMPT_INJECTION_BLOCKED`).
5. **Sensitive Telemetry Exfiltration & SSRF:** Mitigated via HTTPS-only endpoints, private-IP/metadata blocking, disabled redirects, and data-residency declarations (`403 EGRESS_POLICY_BLOCKED`).
6. **Silent Upstream Agent Drift:** Mitigated via deterministic SHA-256 `manifest_fingerprint` pinning (`403 EXTERNAL_AGENT_DRIFT_FROZEN`).

## Reporting a Vulnerability

If you discover a vulnerability in the specification, schemas, conformance verifier, or reference sidecar:
- **Do not** open a public issue with exploit details.
- Report privately via GitHub Security Advisories (**Security → Report a vulnerability**) on this repository.
- We will acknowledge receipt within 48 hours and coordinate disclosure prior to publishing a fix.
