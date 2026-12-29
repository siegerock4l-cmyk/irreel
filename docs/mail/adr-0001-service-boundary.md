# ADR-0001: IRRÉEL MAIL Service Boundary

- Status: Accepted for initial engineering
- Date: 2026-12-30

## Context

IRRÉEL MAIL belongs to the wider IRRÉEL ecosystem, but email infrastructure has distinct availability, security, abuse, deliverability, and data-retention requirements. Coupling mail transport and mailbox storage to the main website deployment would increase operational risk.

## Decision

Operate IRRÉEL MAIL as a separately deployable service with its own mail transport, mailbox storage, provisioning interfaces, security controls, and operational runbooks.

Shared IRRÉEL identity, UI components, and account experiences may be integrated through explicit APIs. They do not grant the wider website or NEXUS unrestricted access to mailbox contents or cryptographic secrets.

## Consequences

- Independent deployment and incident response.
- Clear interfaces for identity and provisioning.
- Separate access control for mail operations.
- Public website outages should not automatically interrupt mail transport.
- Additional integration and monitoring work is required.
