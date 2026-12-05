# Evidence Standard

Reports must distinguish requested work, actual changes, verified outcomes, and uncertainty.

## Evidence quality
Evidence should be direct (commands, outputs, tests, diffs, paths, commit IDs), relevant to acceptance criteria, reproducible where practical, scoped to the claim, and honest about failures and limitations.

## Status vocabulary
| Status | Meaning |
|---|---|
| NOT_STARTED | Work/check has not begun |
| IN_PROGRESS | Work/check is underway |
| READY_FOR_REVIEW | Evidence assembled; human review pending |
| PASS | Defined check ran and passed |
| FAIL | Defined check ran and failed |
| BLOCKED | Cannot proceed due to dependency, permission, or external condition |
| UNVERIFIED | Evidence insufficient or behavior could not be checked |
| WAIVED | Authorized human explicitly waived a check; rationale recorded |
| ACCEPTED | Human accepted the result or decision |

A command not run is NOT RUN, never PASS. An agent cannot mark its own work ACCEPTED.

## Verification categories
Select relevant categories: static inspection/diff; unit, integration, and end-to-end tests; positive behavior; negative/invalid inputs; boundaries; failure/timeout/retry/recovery; security/privacy/authorization/secret handling; regression/compatibility; build/typecheck/lint/package/deploy checks. For higher-risk work, explain omitted material categories.

## Claim discipline
- Implemented: artifact change exists.
- Build passed: build command actually ran and exited successfully.
- Tested: named tests/commands and observed outcomes are available.
- Runtime verified: executed in the relevant runtime/environment.
- Deployed: completed deployment evidence exists for the named target.
- Secure/production-ready: cannot be claimed from tests alone.

Use the execution report template. Include task class, scope, traceability, changed artifacts, exact commands/results, failures, unrun checks, environment limitations, residual risks, review state, Git state, and outstanding authorization.
