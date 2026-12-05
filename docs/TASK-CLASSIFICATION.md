# Task Classification

EEP uses five risk classes. Classification determines process depth; it does not grant permission. The agent proposes a class and explains the drivers. The user may override. Mixed tasks take the highest applicable class. Ambiguity or uncertainty escalates until clarified.

| Class | Typical work | Minimum process |
|---|---|---|
| **T0 — Trivial** | Explanation, typo, formatting, isolated wording | Clarify intent; bounded change if authorized; basic verification |
| **T1 — Low** | Small isolated fix, narrow docs/code change, test addition | Brief discovery, acceptance check, targeted tests, concise report |
| **T2 — Moderate** | Multi-file feature, refactor, API behavior change, dependency update | Explicit specification, impact review, plan, regression tests, evidence |
| **T3 — High** | Auth/security/data model/migration, broad architecture, sensitive data, release-critical behavior | Detailed design and threat analysis, staged execution, failure/security testing, independent review |
| **T4 — Critical** | Production infrastructure/data operations, destructive migrations, credential rotation, irreversible/high-blast-radius actions | Formal change and recovery plan, action-by-action authorization, independent approval, monitoring |

## Risk dimensions
Consider blast radius, reversibility, security/privacy, data integrity, operational impact, uncertainty, and privilege.

A small code change that modifies authentication is at least T3. A docs change describing destructive production procedures may be T3/T4. A task that unexpectedly touches secrets, production data, or unrelated modules must stop and be reclassified.

Record proposed class, drivers, user override, and escalation. Do not down-classify to avoid review. Classification never substitutes for authorization.
