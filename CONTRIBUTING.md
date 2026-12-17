# Contributing to Clavigr

Thanks for your interest. Read the [README](README.md), [SECURITY.md](SECURITY.md), and [ROADMAP.md](ROADMAP.md) before starting.

## What we are looking for
- Backend developer (Go/Python) — orchestrator, tool calling, validation, journal, arsenal.
- UE5 developer — world generation, cameras, agent, NPCs.
- Tech Artist / Lighting Artist — lookdev.
- Pentest consultant — validation of safeguards and scenarios.
- Game designer — loops, economy, pretexts.
- Technical writer — documentation, schemas.

## What we refuse
- Any PR that weakens the Guard, the scope, the journal, or arsenal verification.
- Any PR that lets the LLM generate code, a binary, or invent a tool.
- Any PR that adds a real crypto transaction.
- Any PR targeting non-consenting systems.
- Any PR disabling dry-run by default.
- Any PR without tests for executable code.

## How to propose
1. **Issue first** for large contributions: problem, proposed approach, impact on architecture/security/roadmap, alternatives.
2. **Pull Request**: one PR = one topic. Clear title (`feat:`, `fix:`, `docs:`, `chore:`, `security:`). Reference the issue (`Closes #42`). Tests for executable code. Documentation updated.
3. **Review**: at least one maintainer; **two** for security-touching PRs. No merge without green CI.

## Commit convention
`feat:`, `fix:`, `docs:`, `chore:`, `security:`.

## Tests
Unit tests, integration tests, security tests for gates, scope, journal. GitHub Actions CI is mandatory.

## Code style
Follow surrounding style. No massive reformatting. Comments in English in code, English or French in docs.

## Documentation
Design decisions in `docs/design/`. Protocol changes in `docs/protocol/`. README and ROADMAP are living documents.

## Security
Never commit secrets, keys, tokens, or real scan data. Use GitHub Security Advisories for vulnerabilities.

## Code of conduct
See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Respect is non-negotiable.

## License
By contributing, you agree that your contribution is published under AGPL-3.0.

## Questions
Open an issue with the `question` label or join the Discord.
