# Civilisation Protocol Stack (CPS)

**Version:** 0.1  
**Status:** Proposed internal standards programme

CPS is the versioned family of service contracts and interoperability conventions used by IRRÉEL institutions. It is not a new internet transport protocol and must not reinvent established cryptography, authentication or networking standards.

## Protocol families
| Identifier | Domain | Responsibility |
|---|---|---|
| CPS-ID | Identity | Stable participant and institution references |
| CPS-AUTH | Authorisation | Permission requests, scopes and decisions |
| CPS-DATA | Data exchange | Typed, versioned data contracts |
| CPS-MSG | Messaging | Service-to-service message contracts |
| CPS-EVENT | Events | Event envelope, delivery and idempotency |
| CPS-ECON | Economy | Transaction and accounting interfaces |
| CPS-MEDIA | Media | Media metadata, rights and distribution references |
| CPS-GOV | Governance | Institutional records, decisions and policy versions |

## Common requirements
Every CPS specification must define identifier and semantic version, scope and non-goals, data model and JSON Schema, authentication and authorisation requirements, validation and error model, idempotency and retry behaviour where relevant, privacy and data classification, security considerations, compatibility and deprecation policy, and conformance tests.

## Common API conventions
- HTTPS for public service APIs.
- OpenAPI for HTTP contracts.
- JSON Schema for structured payloads.
- Stable opaque identifiers; do not expose sequential database IDs as public identity.
- UTC timestamps in ISO 8601 format.
- Explicit API versioning and documented deprecation.
- Correlation/request IDs for traceability.
- Consistent error envelopes without leaking secrets or private data.
- Pagination, filtering and rate limits documented per service.

## Event envelope
A proposed event envelope includes event_id (globally unique), event_type (namespaced), schema_version, occurred_at (UTC), producer (authenticated service identity), subject (relevant opaque participant/institution/resource identifier where permitted), correlation_id, idempotency_key, data_classification and typed payload.

Events must not become an unreviewed mechanism for broadcasting personal data. Consumers require an explicit subscription and access policy.

## Identity and authorisation
CPS-ID defines references, not a universal plaintext username or email address. Authentication should use established standards such as OIDC/OAuth 2.1 and WebAuthn where suitable. CPS-AUTH requires server-side, deny-by-default authorisation and explicit scopes.

## Governance of standards
Specifications are proposed through version-controlled changes, reviewed for compatibility, privacy and security, then accepted by the authorised standards owner. Breaking changes require migration guidance and a published deprecation window.
