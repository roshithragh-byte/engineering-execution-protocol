# Authorization Matrix

Tool availability is not authorization. Permission to read does not imply permission to modify.

| Action | Default | Required authority |
|---|---|---|
| Read files, inspect metadata, search, analyze, draft | Allowed within task scope | User request / project policy |
| Run safe, non-destructive local inspection and tests | Allowed when relevant | User request / project policy |
| Modify scoped files | Not implied by read access | Explicit authorization to implement/edit |
| Modify files outside scope | Prohibited by default | New explicit scope approval |
| Install/update dependencies or alter build config | Not implied | Explicit authorization |
| Destructive commands, delete data, reset state | Prohibited by default | Specific approval after impact explanation |
| Access secrets/credential stores | Restricted | Explicit need, least privilege, secure handling |
| Create branch or modify Git history | Not implied | Explicit authorization |
| Commit | Not implied by edit authorization | Explicit authorization to commit |
| Push | Not implied by commit authorization | Explicit authorization to push |
| Open/update/merge PR | Not implied by push authorization | Explicit authorization for the specific action |
| Deploy/release | Prohibited by default | Explicit target and release authorization |
| Production data/infrastructure operation | Prohibited by default | Action-specific approval and safeguards |

Authorization must be explicit, specific, current, and obtained before the action. Re-confirm if target, scope, risk, or consequences materially change. Implementing a feature does not automatically authorize dependency installation, Git operations, release, deployment, or production operations.

## Stop conditions
Stop and ask if policy conflicts, target/environment is ambiguous, action is destructive or externally visible, unexpected user changes or merge conflicts appear, credentials are unavailable, tool behavior is unknown and material, or evidence indicates broader impact than approved.

For consequential actions, record approving instruction, action, target, scope, and time/context when available. Never manufacture approval.
