# IRRÉEL System Architecture

**Version:** 0.1  
**Status:** Foundational architecture; implementation decisions remain subject to repository and service discovery.

## 1. System objective
Build an independent digital environment in which people and institutions can establish identities, communicate, create, discover, publish, collaborate and transact through interoperable services.

The architecture must support global participation, institutional autonomy, data portability and gradual infrastructure independence.

## 2. Architectural invariants
1. One civilisation; multiple independently operated services.
2. Hybrid identity: universal participant identity plus institutional identities.
3. Open participation with scoped permissions and abuse prevention.
4. Hybrid economy; no speculative token prerequisite.
5. Global-compatible architecture with regional data controls.
6. No unrestricted shared database.
7. No AI self-escalation of permissions.
8. No single service failure should disable unrelated institutions.
9. Existing IRRÉEL applications and identity implementations must be discovered before new systems are built.
10. Prefer proven open standards and portable implementations.

## 3. Logical layers
### A. Foundation and protocols
Versioned service contracts, identity and authorisation standards, event envelopes, service discovery, cryptographic signing, transport security, compatibility and conformance tests.

### B. Network and compute
DNS and domain management, hosting, containers and deployment, regional routing, content delivery, object storage, backups, observability, incident response and disaster recovery.

### C. Data and knowledge
Institution-owned data domains, relational transactional stores, object storage, search indexes, event streams, durable outboxes, data classification, retention, export and deletion controls.

### D. Identity and trust
Universal participant subject identifier, institutional identities and memberships, authentication and federation, scoped authorisation and consent, service identities, delegated agent credentials, audit records and account recovery.

### E. Economy
Double-entry accounting ledger, billing and subscription records, payment-provider adapters, creator earnings, marketplace contracts, reconciliation, refunds, disputes and reporting. Custody, stored value, remittance and settlement require separate legal assessment.

### F. Intelligence
Model-independent AI gateway, NEXUS operational integration, personal agents with participant-scoped permissions, institutional agents with delegated service permissions, tool allowlists, approval gates, budgets and audit trails.

### G. Institutions and applications
Initial domains include identity, network, intelligence, communications, culture, economy and research. Each service has its own data ownership, deployment lifecycle and access policy.

### H. Unified environment
A common entry point for identity, search, service discovery, notifications, personal library and navigation. The interface must not bypass institutional authorisation.

## 4. Reference deployment topology
- Public edge: DNS, TLS, routing, rate limits and API gateway.
- Application services: independently deployable institution services.
- Data plane: isolated databases, object stores and search indexes.
- Event plane: durable inter-service events and outbox processing.
- Operations plane: monitoring, deployment, secrets, audit and incident response.
- Recovery plane: encrypted backups, restore procedures and regional recovery.

Start with a small number of deployable components and explicit boundaries. Do not introduce distributed microservices, a custom blockchain or bespoke networking protocols before there is a demonstrated requirement.

## 5. Identity integration constraint
IRRÉEL has existing application and identity-related work. Before implementing a new identity provider or account database, inventory:
- Existing IRRÉEL Online authentication, user IDs, sessions and authorisation.
- IRRÉEL MAIL identity and mailbox provisioning contracts.
- Identity Atlas scope and data model.
- NEXUS service authentication and secrets handling.

Produce a source-of-truth and migration/federation decision. Do not create competing user accounts or silently merge identity domains.

## 6. Global architecture
Global from inception means internationally reachable public services, region-aware deployment, explicit data residency and transfer policies, provider abstraction where useful, regional backups, localisation and jurisdiction-aware payment/compliance availability. It does not require global active-active databases on day one.

## 7. Initial technology posture
Technology choices are provisional until discovery and proof-of-concept testing.

Prefer PostgreSQL for transactional relational data, OpenAPI and JSON Schema for service contracts, OIDC/OAuth 2.1 and WebAuthn for identity integration, S3-compatible object storage, OpenTelemetry-compatible observability, containers and infrastructure-as-code.

Do not select a new database, identity provider, event broker or hosting platform solely because it appears in a reference architecture. Reuse compatible existing infrastructure where safe and portable.

## 8. Quality attributes and acceptance
Security: threat models, least privilege, secret management and audit. Reliability: health checks, bounded retries, idempotency and recovery tests. Portability: exportable data and documented APIs. Interoperability: versioned contracts and conformance tests. Privacy: data minimisation and purpose-limited access. Operability: logs, metrics, traces, runbooks and rollback plans. Accessibility: usable interfaces and semantic controls.

## 9. Architecture decision records
Every consequential decision must record ID and date, status, context, decision and alternatives, security/privacy implications, operational and migration consequences, owner and review trigger.
