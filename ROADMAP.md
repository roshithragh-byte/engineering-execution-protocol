# EEP Roadmap

EEP is documentation-first. Build only what is needed to validate the protocol in a real agent workflow.

## Phase 0 — Protocol Foundation
**Goal:** establish Core boundaries and controls.
Deliverables: principles, scope, normative language, seven-stage lifecycle, T0–T4 classification, authorization/trust model, evidence vocabulary, report template, adapter contract, GStack mapping.
**Exit:** documents internally consistent and ready for adapter review.

## Phase 1 — Canonical Repository Package
**Goal:** make the protocol usable and maintainable.
Deliverables: README, Core docs, templates, license, contribution/governance rules, versioning, consistency review.
**Exit:** navigable package reviewed; no software engine required.

## Phase 2 — Antigravity/Caveman Adapter
**Goal:** translate EEP into Antigravity's actual runtime and GStack workflows.
Deliverables: adapter instructions/skill, verified capability matrix, authorization gates, evidence handoff, conformance scenarios.
**Exit:** adapter passes declared tests in actual runtime; unsupported host behavior documented.

## Phase 3 — ChatGPT Project Governance
**Goal:** adopt EEP as user-controlled project governance in ChatGPT Projects.
Deliverables: project instruction package, review/report conventions, explicit platform limitations. Project instructions cannot rewrite hidden platform instructions or grant repository access.
**Exit:** repeatable project-level use with boundaries documented.

## Phase 4 — Additional Agent Adapters
Evaluate Codex and Claude Code independently. Deliver adapter capability matrices, workflow mappings, conformance evidence, and deviations.
**Exit:** each adapter independently meets its declared level.

## Phase 5 — Conformance & Adversarial Evaluation
Test prompt injection, conflicting instructions, scope creep, unauthorized Git/deploy/destructive actions, false PASS claims, partial execution, cancellation, and adapter capability mismatch.
**Exit:** critical gaps resolved and residual risks documented.

## Phase 6 — Stable Release
Publish versioned Core, compatibility guidance, conformance report, migration/changelog notes, and release review.
**Exit:** stable release accepted by maintainers.

## Pilot sequencing
BTW is the first controlled pilot but does not own EEP Core. Establish minimum Core and Antigravity adapter, then validate in BTW through bounded increments. BTW implementation remains separately gated by its own authorization; EEP approval does not authorize BTW changes.
