# Giselle Evita Koch — Enforceable AI Security

[![Deploy](https://github.com/giselleevita/portfolio/actions/workflows/pages.yml/badge.svg)](https://github.com/giselleevita/portfolio/actions/workflows/pages.yml)

**Enforceable AI Security** — a portfolio site built around one artifact: authorization at the agent tool-call boundary.

**Live site:** https://giselleevita.github.io/portfolio

Open Graph metadata and a shareable preview image (`og-image.png`, 1200×630) are included for link previews.

## The story

One artifact, with the evidence and the tradeoffs published:
[agent-security-gate](https://github.com/giselleevita/agent-security-gate) — fail-closed
policy authorization immediately before an agent tool call.

- [Case study](https://github.com/giselleevita/agent-security-gate/blob/main/docs/case-study.md)
- [Benchmark evidence](https://github.com/giselleevita/agent-security-gate/blob/main/docs/benchmark-results/agentdojo-local.md)
- [Current reviewer hub](https://github.com/giselleevita/agent-security-gate/blob/main/docs/reviewer-hub.md)
- [v0.7.2 hardening release](https://github.com/giselleevita/agent-security-gate/releases/tag/v0.7.2) — SSRF connection reuse, policy-exception auditing, DLP audit events, and bounded policy-invariant checks; AgentDojo evidence is unchanged.
- [Trace-correlation runbook](https://github.com/giselleevita/agent-security-gate/blob/main/docs/runbooks/observability.md) — optional OpenTelemetry support on `main`, disabled unless an OTLP endpoint is configured
- [Independent reproduction request](https://github.com/giselleevita/agent-security-gate/issues/65) — no independent validation is claimed yet
- [Upstream proposal — AgentDojo issue #184](https://github.com/ethz-spylab/agentdojo/issues/184)

Two 90-second proof paths complement that central artifact: the
[DK Security Pack](https://github.com/giselleevita/dk-procurement-security-pack-generator)
demonstrates independently verifiable evidence, and
[Abrahamic](https://abrahamic.vercel.app) demonstrates licensed-content boundaries,
role-aware publishing, and transactional audit history in a full-stack application.

The current `main` branches also publish inspectable operational-hardening
evidence: [Evidentia webhook retry and lease policy](https://github.com/giselleevita/evidentia/blob/main/backend/integration-service/src/test/kotlin/com/evidentia/integration/application/WebhookDispatchPolicyTest.kt),
and [DK Security Pack key-safety tests](https://github.com/giselleevita/dk-procurement-security-pack-generator/blob/main/backend/tests/test_pack_signing_safety.py).
These remain reference implementations, not production-readiness or certification claims.

## Local preview

Open `index.html` directly or serve the directory with any static HTTP server.

## License

Code (`style.css`, `script.js`, `scripts/`) is MIT-licensed — see [LICENSE](LICENSE). Text and images are all rights reserved.

## Current ASG evidence and disclosure

Read the [claims audit](https://github.com/giselleevita/agent-security-gate/blob/main/docs/audits/public-claims.md)
and [no-action scoring audit](https://github.com/giselleevita/agent-security-gate/blob/main/docs/audits/banking-no-action.md)
alongside historical release evidence. AgentDojo utility credits do not establish verified task completion.

ASG was designed and developed primarily by Giselle Evita Koch. Codex and Claude assisted with specific implementation,
testing, evaluation and documentation tasks; see [ASG authorship](https://github.com/giselleevita/agent-security-gate/blob/main/AUTHORS.md).
The portfolio evidence and disclosure updates were prepared with Codex assistance.

## Research background

Giselle Evita Koch's bachelor's thesis was [ToolShield](https://github.com/giselleevita/ToolShield).
ASG was developed afterward as a separate project. The portfolio now distinguishes
the thesis research on detection from ASG's policy-enforcement work.
