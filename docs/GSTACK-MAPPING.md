# GStack Workflow Mapping

EEP is the governing lifecycle. GStack provides workflows that may implement parts of it; it does not replace EEP authorization, evidence, or human approval.

| EEP stage | GStack workflow | Intended use |
|---|---|---|
| EEP-01 Discovery | /office-hours | Clarify problem, user value, scope, assumptions |
| EEP-02 Specification | /spec | Requirements and acceptance criteria |
| EEP-03 Impact/design | /plan-eng-review | Architecture, reliability, security, trade-offs |
| EEP-04 Planning | /autoplan | Approved work into bounded tasks |
| EEP-05 Execution | /careful, /guard | Careful execution and safety constraints |
| EEP-06 Validation | /qa, /eval-plan, /review | Test, evaluate, inspect changes |
| EEP-07 Review/release readiness | /freeze, /review, /ship | Freeze scope, review, release preparation |

## Operating rules
- EEP determines required stages and approvals; GStack helps perform the work.
- Verify a workflow is installed before invoking it.
- If unavailable, use an equivalent manual procedure and record the substitution.
- GStack output is evidence input, not automatic approval.
- /ship MUST NOT be invoked until the user explicitly authorizes the release action and target.
- /guard and /careful do not grant permission for destructive operations.
- Back QA and review claims with actual artifacts, commands, or observations.

## Initial adapter
The first adapter target is Google Antigravity with Caveman/GStack. Verify actual host capabilities, context behavior, tools, and limitations through runtime tests rather than assumptions.
