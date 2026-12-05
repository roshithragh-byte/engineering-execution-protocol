# EEP Lifecycle

The seven stages are logical controls, not necessarily seven separate documents. The agent proposes and executes within authorized scope; the user retains authority over scope and consequential actions.

## EEP-01 — Discovery
Establish the requested outcome and actual starting state. Inspect repository structure, relevant files, Git state, runtime, dependencies, tests, constraints, and unknowns. Separate observed facts from assumptions. Avoid modifications unless authorized.
**Exit:** baseline, constraints, unknowns, and proposed task class.

## EEP-02 — Specification
Define outcome, in-scope/out-of-scope items, functional and non-functional requirements, verifiable acceptance criteria, compatibility/security/privacy constraints, dependencies, and unresolved decisions. Obtain user approval for material scope and design decisions.
**Exit:** accepted specification or explicit direction to use a lightweight specification.

## EEP-03 — Impact Analysis & Design Review
Assess affected components, data flows, interfaces, APIs/schemas, dependencies, performance, security, privacy, migration, rollback, observability, and compatibility as relevant. Record material trade-offs and unresolved risks.
**Exit:** design direction, risks, mitigations, blockers.

## EEP-04 — Execution Planning
Break approved scope into ordered, bounded, reviewable tasks. Each task should identify objective, affected artifacts, prerequisites, acceptance criteria, validation, and recovery approach where relevant.
**Exit:** execution plan and authorization for the next increment.

## EEP-05 — Controlled Execution
Change only authorized artifacts. Inspect before modifying; preserve user changes; avoid unrelated cleanup; request approval before crossing action boundaries; report scope changes; protect secrets. Do not infer permission to install dependencies, run destructive commands, commit, push, merge, deploy, or operate production.
**Exit:** completed authorized increment and change inventory.

## EEP-06 — Validation & Adversarial Self-Review
Run relevant positive, negative, boundary, failure/recovery, security, and regression checks. Report exact commands, outcomes, skipped tests, limitations, and failures. A test not run is NOT RUN, not PASS. Review for scope creep, side effects, privilege escalation, injection, secret exposure, error handling gaps, race conditions, and compatibility breaks.
**Exit:** evidence-backed status and residual risks.

## EEP-07 — Independent Review & Authorization
Provide outcome, changed artifacts, tests, exact results, deviations, limitations, residual risks, follow-ups, and Git/release state. Independent review is strongly recommended for T3/T4 and security-sensitive work. Never claim user approval unless explicitly granted.
**Exit:** accepted, changes requested, blocked, or deferred.

## Scaling
T0/T1 may combine stages into a concise exchange. T2+ normally needs explicit specification, impact review, plan, and evidence. T3/T4 require explicit approval gates and independent review appropriate to risk.
