# Contributing to the Open Support Agent Protocol (OSAP)

OSAP is an open, vendor-neutral specification licensed under **Apache 2.0**. Contributions from enterprise security teams, SRE practitioners, and AI agent vendors are welcome.

## How Changes Work (Open RFC Process)

1. **Spec proposals:** Open an Issue or Pull Request modifying `spec/OSAP-v1.0.md` and the corresponding Draft 2020-12 schema under `schemas/`.
2. **Backward compatibility:** Additive optional fields increment minor versions (`1.x`). Breaking changes to required fields or security invariants require a major version (`2.0`) and RFC review.
3. **Conformance tests ship with spec changes:** Every new normative requirement (`MUST` / `MUST NOT`) must include an automated check in `conformance/osap_verify.py` and a unit test in `conformance/test_conformance.py`.
4. **No vendor lock-in:** Specifications and schemas must remain cloud-neutral and vendor-neutral across Azure, AWS, GCP, Kubernetes, and on-premises environments.
5. **Security & privacy hygiene:** Never commit real credentials, tokens, subscription/account IDs, or personal data. Use generic placeholders (`contoso.com`, `00000000-0000-0000-0000-000000000000`).

## Submitting a Vendor / Agent Conformance Report

To list an agent or control plane as **OSAP Level 1, 2, or 3 Conformant**:
1. Run `python conformance/osap_verify.py endpoint <your-endpoint> --level 2 --json-out report.json`.
2. Ensure all required checks return `PASS` (no warnings or exemptions).
3. Open a Pull Request adding your agent's manifest metadata and conformance report summary.
