# Project EEP Policy

> Copy into the adopting repository and replace placeholders. Do not weaken mandatory EEP controls.

## Project identity
- Project: [name]
- Repository: [owner/repository]
- EEP Core version: [version]
- Agent adapter(s): [agent/version]
- Policy owner: [role/person]
- Last reviewed: [YYYY-MM-DD]

## Purpose and constraints
- Product/system purpose: [description]
- Critical workflows: [list]
- Compliance constraints: [if applicable]
- Availability/data-integrity expectations: [if applicable]

## Architecture and source of truth
- Architecture docs: [paths/links]
- API/schema contracts: [paths/links]
- Decision records: [paths/links]
- Tests/build/lint/typecheck commands: [commands]
- Deployment documentation: [paths/links]

## Scope and change boundaries
- Allowed paths: [paths]
- Restricted paths: [paths]
- Generated files policy: [rules]
- Dependency change policy: [approval]
- Database migration policy: [approval and rollback]
- Secrets policy: never commit secrets; approved store [name]

## Risk and validation
- T3 triggers: [security/auth/data/architecture]
- T4 triggers: [production/destructive/irreversible]
- Required independent reviewers: [roles]
- Required checks by change type: [commands]
- Security/privacy checks: [rules]
- Required evidence artifacts: [paths]

## Authorization
Adopt the EEP Authorization Matrix. Add stricter gates for file modification, dependency installation, branch/commit/push, PR/merge, deployment/release, and production operations: [rules].

## Agent-specific notes
- Verified skills/workflows: [list]
- Tool limitations: [known limitations]
- Context-sharing boundaries: [rules]
- Manual fallbacks: [rules]

## Exceptions and waivers
Record exact requirement, reason, risk, compensating control, approving authority, and date. Agents cannot approve their own waivers.

## Policy history
| Date | Change | Author/approver |
|---|---|---|
| [YYYY-MM-DD] | Initial adoption | [name/role] |
