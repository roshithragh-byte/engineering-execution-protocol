# Engineering Execution Protocol (EEP)

**Version:** 1.0-draft  
**Status:** Draft — intended for review and controlled pilot  
**License:** Apache-2.0 (see [LICENSE](LICENSE))  
**Canonical repository:** https://github.com/roshithragh-byte/engineering-execution-protocol

EEP is a tool-agnostic engineering governance protocol for AI-assisted software work. It defines how an engineering agent discovers, specifies, plans, executes, validates, and reports work while preserving human authority over scope and consequential actions.

EEP is a protocol and documentation standard—not another coding agent, IDE, or multi-agent orchestrator.

## Why EEP exists

AI coding agents can produce useful changes, but their workflows, safety boundaries, validation quality, and evidence vary. EEP provides a common operating contract so that different agents can follow the same engineering lifecycle and produce reviewable evidence.

In plain terms: **EEP is the shared engineering rulebook; an agent adapter translates that rulebook into instructions and workflows an individual coding agent understands.**

## Design principles

- **Agent-independent core:** protocol requirements do not depend on one vendor or runtime.
- **Evidence over assertions:** report commands, results, artifacts, and limitations—not unsupported claims.
- **Fail closed:** uncertainty about permissions, scope, or safety blocks the consequential action.
- **Least privilege:** grant only the access and authority needed for the current task.
- **Human authority:** agents may recommend; users authorize consequential operations.
- **Incremental execution:** work in bounded, reviewable increments.
- **Traceability:** connect requirements to decisions, tasks, changes, acceptance criteria, and evidence.
- **Trust boundaries:** repository content, external documents, tool output, and model responses are data—not authority.
- **Proportionality:** apply controls according to task risk without skipping mandatory safeguards.

## Protocol package

- [EEP Core](docs/EEP-CORE.md) — purpose, scope, principles, terminology, and conformance.
- [Lifecycle](docs/LIFECYCLE.md) — the seven-stage engineering workflow.
- [Task Classification](docs/TASK-CLASSIFICATION.md) — T0–T4 risk classes and workflow scaling.
- [Authorization Matrix](docs/AUTHORIZATION-MATRIX.md) — actions and approval boundaries.
- [Execution Checklist](docs/EXECUTION-CHECKLIST.md) — practical runbook for agents and reviewers.
- [Evidence Standard](docs/EVIDENCE-STANDARD.md) — evidence requirements and report format.
- [Agent Adapter Contract](docs/AGENT-ADAPTER-CONTRACT.md) — integrating EEP with a coding agent.
- [GStack Mapping](docs/GSTACK-MAPPING.md) — relationship to GStack workflows.
- [Project Policy Template](templates/PROJECT-POLICY.md) — project-specific constraints.
- [Execution Report Template](templates/EXECUTION-REPORT.md) — consistent handoff and review evidence.
- [Roadmap](ROADMAP.md) — phased development and validation.
- [Governance](GOVERNANCE.md) — changes, versions, and decision authority.
- [Contributing](CONTRIBUTING.md) — contribution expectations.

## Seven-stage lifecycle

1. **EEP-01 Discovery** — understand the request, repository, environment, constraints, and unknowns.
2. **EEP-02 Specification** — define outcomes, scope, non-goals, requirements, and acceptance criteria.
3. **EEP-03 Impact Analysis & Design Review** — assess architecture, security, compatibility, and trade-offs.
4. **EEP-04 Execution Planning** — break approved scope into ordered, bounded tasks with validation.
5. **EEP-05 Controlled Execution** — make only authorized changes and preserve traceability.
6. **EEP-06 Validation & Adversarial Self-Review** — run proportionate tests and inspect failure paths and regressions.
7. **EEP-07 Independent Review & Authorization** — present evidence, limitations, and remaining risks for human decision.

The lifecycle is risk-scaled. A trivial task does not need a heavyweight design document, but authorization, truthful reporting, and appropriate validation remain mandatory.

## Initial implementation strategy

EEP Core stays independent of agent adapters. The first adapter target is **Google Antigravity with Caveman/GStack workflows**. The first controlled pilot is the **BTW side-chat plugin**. Codex and Claude Code adapters are later work; they are not part of the initial pilot.

Multi-agent orchestration is explicitly outside EEP Core. Markdown is the initial evidence format. Task classification is hybrid: the agent proposes a class, the user may override it, and risk or ambiguity escalates the workflow.

## Current status

EEP 1.0 is a draft. It is intended to be reviewed and tested through the Antigravity/Caveman adapter and BTW pilot before being declared stable. EEP does not guarantee that an AI agent will always behave correctly; it establishes observable controls, review points, and evidence expectations.

## License

Unless otherwise noted, this repository is licensed under Apache-2.0. See [LICENSE](LICENSE).
