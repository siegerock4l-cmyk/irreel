# IRRÉEL Security Baseline

**Version:** 0.1  
**Status:** Minimum design baseline; implementation controls require verification.

## 1. Identity and access
- Deny by default.
- Separate authentication from authorisation.
- Enforce permissions server-side.
- Use short-lived access tokens and secure session handling.
- Prefer passkeys/WebAuthn where compatible.
- Require MFA for privileged operators.
- Use distinct human, service and agent identities.
- Scope service credentials by institution, resource and action.
- Provide revocation, expiry and periodic access review.

## 2. Secrets and cryptography
- Never commit secrets, private keys, tokens or production environment files.
- Use managed secret storage and rotation.
- Use established, maintained cryptographic libraries and protocols.
- Encrypt sensitive data in transit and at rest where appropriate.
- Hash passwords with a modern password hashing algorithm if passwords are supported.
- Never store recovery codes or credentials in plaintext.

## 3. Data protection
- Classify data by sensitivity and purpose.
- Minimise collection and retention.
- Separate institutional data domains.
- Record lawful purpose and cross-border transfer constraints.
- Provide controlled export, correction and deletion workflows.
- Do not put private personal data or secrets into event payloads unless strictly necessary and explicitly authorised.

## 4. API and application security
- Validate inputs and outputs.
- Apply rate limits and abuse controls.
- Use CSRF protections where cookie-based sessions require them.
- Apply secure CORS and content security policies.
- Prevent object-level authorisation failures.
- Use idempotency for retryable state-changing operations.
- Avoid leaking stack traces, secrets or internal identifiers in public errors.
- Pin and scan dependencies.

## 5. AI and agent safety
- Agents use dedicated service identities.
- Tool permissions are allowlisted and scoped.
- Financial, destructive, legal, security-sensitive and irreversible actions require human approval.
- Log actor, tool, scope, decision and result without unnecessarily recording sensitive content.
- Agents cannot self-issue credentials or expand their own permissions.
- Separate personal-agent authority from institutional-agent authority.

## 6. Operations
- Maintain asset and dependency inventories.
- Centralise security-relevant audit events.
- Monitor authentication anomalies and service health.
- Maintain incident response and vulnerability disclosure processes.
- Test backups by restoring them.
- Define recovery objectives per service.
- Review deployment and rollback procedures.
- Perform independent security review before high-risk production launches.

## 7. Required threat models
At minimum assess account takeover and recovery abuse, cross-tenant and cross-institution data access, privilege escalation, credential and secret leakage, malicious or compromised service integrations, event replay and duplicate processing, AI prompt injection and tool misuse, payment fraud and ledger tampering, data exfiltration and unsafe cross-border replication, denial of service and infrastructure provider failure.

## 8. Evidence standard
Do not claim a control is implemented because it appears in documentation. Record the repository, commit, test, configuration evidence and verification date for each implemented control.
