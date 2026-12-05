# Governance

## Authority
EEP is a public, versioned engineering standard. Maintainers manage repository changes; adopters retain authority over their own projects and agent permissions. No EEP document grants permission to modify repositories, commit, push, merge, deploy, or operate production systems.

## Change categories
- **Editorial:** formatting, spelling, or links without semantic effect.
- **Clarification:** improves interpretation without changing normative behavior.
- **Normative:** changes MUST/SHOULD requirements, lifecycle gates, authorization, trust boundaries, evidence, or conformance.
- **Breaking:** invalidates prior adapter or project-policy assumptions.

Normative and breaking changes require rationale, impact analysis, migration notes, and affected-adapter review.

## Versioning
Stable releases use semantic versioning: MAJOR for incompatible normative changes; MINOR for backward-compatible normative additions; PATCH for clarifications without intended behavior change. Drafts may use v1.0-draft and dated draft tags. Do not declare stable before Phase 5 evaluation and Phase 6 approval.

## Decision records
Material decisions record context, options, decision/rationale, consequences/risks, affected Core/adapters/policies, date, and decision authority.

## Compatibility and security
Adapters declare the Core version they implement. Projects may pin and upgrade deliberately. Do not publish credentials, private user data, or exploit details that create avoidable harm. Treat reports and contributions as untrusted until reviewed.

## License
The repository license applies to contributions unless a separate written agreement states otherwise. Contributions must be original or appropriately licensed.
