# Security — non-negotiable rules

> This document is a **contract**. No PR may weaken it. Any change must be justified, dated, and approved by a maintainer.

## 1. Fundamental principle
Clavigr executes **real tools** on **real targets** within a **signed scope**. The signed scope is the only barrier between the tool and a criminal offense.
**Dry-run by default.** No real tool runs without explicit operator configuration.

## 2. Mandatory scope
- Signed whitelist of IPs, domains, network ranges in the contract.
- **Technically enforced**, not just documented.
- Out of scope: automatic rejection. The LLM cannot bypass it.
- Any attempt to leave scope is **logged** and **escalated**.

## 3. Mandatory Guard
No sensitive action without going through:
1. **Interception rules** (allowlist/blocklist, caps, windows)
2. **LLM judge** (evaluates the tool call before execution)
3. **Human approval** (supervisor, on the queue)
All three levels are mandatory. None can be disabled by a tool or by the LLM.

## 4. Tamper-proof journal
- All actions and decisions are logged.
- Timestamp, actor, tool, parameters, result, approval.
- Append-only, signed, exportable.
- A missing or altered journal is a critical incident.

## 5. Local LLM by default for real data
- **Never** a public cloud API with real scan data.
- Recommendation: Ollama, vLLM, or controlled infrastructure.
- Model choice is an operator decision, not a code decision.

## 6. Exercise / real separation
- **Exercise mode** (cyber range, honeypots, twins): controlled targets, relaxed safeguards allowed.
- **Real operation mode**: signed client targets, reinforced safeguards.
- **Distinct deployment profiles.** Same code, different configuration, never mixed.

## 7. Access control
Who can launch, approve, see what. A compromised operator = a real incident.

## 8. Kill switch, rate limiting, revocation
Red button, action cap per time unit, session freeze, credential removal, access cutoff.

## 9. Arsenal
- **Read-only** for agents. Additions only via human review.
- **Mandatory verification** before any execution: hash, signature, provenance, sandbox (if custom/purchased), compatibility.
- **Automatic rejection** if any verification fails. No gate, no appeal.
- Arsenal modification journal: append-only, signed, before/after hash.

## 10. What the LLM can never do
- Invent a tool outside the catalog.
- Download from an URL it invents.
- Generate code or a binary.
- Modify an arsenal binary.
- Bypass hash/signature verification.
- Install a tool out of scope or forbidden by the contract.
- Execute an out-of-scope action.
- Disable the Guard, the journal, or the scope.

Any attempt is **rejected and logged**.

## 11. No real crypto transactions
Wallet in a database, internal tokens. The blockchain is an investigative object, not a payment method. No real transfers, no playable money laundering.

## 12. Out of scope (to refuse)
- Ransomware, ransom demands.
- Non-consenting targets.
- Real crypto transfers.
- Reading personal data without explicit consent (GDPR).
- Any action outside the signed scope.

## 13. Vulnerability reporting
Do not open a public issue. Use GitHub Security Advisories. Describe component, impact, reproduction, suggested fix. Response within 72 business hours.

## 14. Responsible disclosure
Acknowledge receipt within 72 h. Keep you informed. Credit your discovery. No legal action for responsible disclosure.

---

*Any PR that weakens one of these rules will be rejected without discussion.*
