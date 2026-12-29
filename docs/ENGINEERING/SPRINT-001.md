# Sprint 001 — Civilisation Foundation

**Status:** Active — documentation submitted for review  
**Scope:** Architecture baseline, protocol conventions, identity discovery, core service proof of concept and security baseline.

## Goal
Establish a source-controlled, testable foundation for IRRÉEL without duplicating existing application, identity, mail or NEXUS implementations.

## Work items
| ID | Work item | Priority | Dependency |
|---|---|---|---|
| IRF-001 | Review and adopt the founding architecture baseline (PR #1) | P0 | — |
| IRF-002 | Establish charter amendment and decision records | P0 | IRF-001 |
| IRF-003 | Define institutional registry schema and lifecycle | P0 | IRF-001 |
| CPS-001 | Establish CPS specification structure and versioning | P0 | IRF-001 |
| CPS-002 | Define common API conventions and error model | P1 | CPS-001 |
| CPS-003 | Define event envelope and delivery semantics | P1 | CPS-001 |
| IRN-001 | Discover and document infrastructure baseline | P0 | IRF-001 |
| IRN-002 | Inventory domains, DNS, environments and service routing | P1 | IRN-001 |
| CORE-001 | Define core service skeleton and boundaries | P1 | IRF-001, CPS-002 |
| CORE-002 | Define data ownership, migration and backup baseline | P1 | IRF-003 |
| IDN-001 | Inventory existing identity systems and decide integration model | P0 | IRF-001 |
| IDN-002 | Build a secure identity integration proof of concept | P1 | IDN-001 |
| IDN-003 | Demonstrate institutional identity and membership boundaries | P1 | IDN-001, IDN-002 |
| NEX-001 | Define NEXUS service identity and delegated permissions | P1 | CPS-001, IDN-001 |
| SEC-001 | Establish threat model and security baseline verification | P0 | IRF-001 |

## Required discovery before implementation
Inspect:
- siegerock4l-cmyk/irreel-online authentication, users, UUIDs, sessions, roles, audit and migrations.
- siegerock4l-cmyk/identity-atlas purpose, schema, deployment and integration boundaries.
- Existing IRRÉEL MAIL work in siegerock4l-cmyk/irreel-online, including mailbox identity/provisioning issues and branch.
- siegerock4l-cmyk/nexus and siegerock4l-cmyk/nexus-zero service identity, permissions, tools and operational boundaries.
- Existing infrastructure, DNS and hosting configuration. Do not assume a VPS or production region exists without evidence.

## Acceptance criteria
- [ ] Founding decisions and charter are version controlled and reviewed.
- [ ] Institutional codes and lifecycle are documented.
- [ ] CPS conventions and versioning are documented.
- [ ] Existing identity implementations are inventoried and a source-of-truth decision is recorded.
- [ ] No duplicate participant account or competing login system is introduced.
- [ ] Infrastructure and domain inventory is evidence-based.
- [ ] Core service boundaries and data ownership are documented.
- [ ] NEXUS receives no authority beyond explicitly scoped service permissions.
- [ ] Security threat model and audit baseline are reviewed.
- [ ] Tests and verification evidence are attached to implementation PRs.

## Explicit non-goals
- No production deployment or DNS changes in this sprint.
- No replacement of IRRÉEL Online authentication.
- No duplicate identity database before discovery.
- No blockchain, token, custody or financial product launch.
- No global active-active database requirement.
- No migration or destructive change to existing repositories.
- No automatic production privileges for NEXUS.

## Delivery discipline
Use feature branches and reviewable pull requests. Preserve existing work. Record commit SHAs, tests, deployment status and verification separately. A specification, branch or merged PR is not proof of production operation.
