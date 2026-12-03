# Security Policy

## Threat Model Summary

OSAP v1.0 is explicitly designed to mitigate the following production agentic threat classes (aligned with **NIST AI 100-2 E2025** and **OWASP Agentic Top 10**):

1. **Cross-Agent Impersonation / Confused Deputy:** Mitigated via per-agent OIDC workload identity or per-agent HMAC + timestamp + nonce with strict `authenticated_caller == agent_key` enforcement.
2. **Unauthorized Production Mutation / Raw Shell Escalation:** Mitigated via Zero Direct Cloud Write + propose-only typed capability schemas + zero self-approval + human Step-Up OBO.
3. **Multi-Agent Split-Brain Collisions:** Mitigated via serialized single-writer blast-radius locks and strictly monotonic `fence_version` verification at the execution boundary (`409 STALE_FENCE`).
4. **Indirect Prompt Injection via External Agent Outputs:** Mitigated via typed finding envelopes, inbound injection scanning/quarantine, and explicit untrusted-data framing.
5. **Sensitive Telemetry Exfiltration & SSRF:** Mitigated via fail-closed egress PII/secret redaction, HTTPS-only domain allow-lists, private-IP/metadata blocking, DNS-rebinding checks, and data-residency policies.
6. **Silent Upstream Agent Drift:** Mitigated via deterministic SHA-256 `manifest_fingerprint` pinning and automatic freeze-on-drift pending admin re-approval.
7. **Tier-0 Privilege Escalation via Kill-Switch:** Operational execution runners MUST NOT hold Tier-0 IAM write roles; containment of legacy direct-write agents MUST route via signed SecOps/SIEM alerts.

## Reporting a Vulnerability

If you discover a vulnerability in the specification, schemas, conformance verifier, or reference sidecar:
- **Do not** open a public issue with exploit details.
- Report privately via GitHub Security Advisories (**Security → Report a vulnerability**) on this repository.
- We will acknowledge receipt within 48 hours and coordinate disclosure prior to publishing a fix.
