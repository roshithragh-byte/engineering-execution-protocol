# Agent Adapter Contract

An adapter translates EEP Core into a specific agent's instruction files, skills, commands, UI, and tools.

## Mandatory responsibilities
An adapter MUST:
1. Load/expose EEP Core and applicable project policy.
2. Identify conflicts or missing policy.
3. Map lifecycle stages to native workflows or documented manual equivalents.
4. Propose task classification and explain risk.
5. Preserve authorization boundaries and require explicit approval for consequential actions.
6. Maintain untrusted-content boundaries.
7. Capture validation evidence and produce the standard execution report.
8. Disclose unavailable capabilities and unsupported host behavior.
9. Fail closed when a required control cannot be enforced.
10. Provide a stop, clarification, and user handoff path.

## Capability declaration
Document availability and limitations for: repository/Git inspection; scoped file modification; shell/tests; dependency installation; branch/commit/push/PR; deployment/production; cancellation; context isolation; evidence export; human approval. State the exact approval mechanism and restrictions.

Do not infer capability from documentation or API names alone. Verify behavior in the actual host runtime.

## Adapter workflow
Identify agent/runtime version; load Core and project policy; inspect workspace and tools; map native workflows; identify missing controls and manual fallbacks; run conformance scenarios; publish capability matrix, limitations, and evidence.

## Fallback and compatibility
If a native workflow is missing, use a documented equivalent and disclose substitution. If an authorization gate cannot be enforced, do not perform the consequential action. Unknown behavior is UNVERIFIED. Declare the Core version implemented. Normative Core changes require adapter impact review and compatibility tests.
