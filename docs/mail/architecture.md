# IRRÉEL MAIL — Initial Architecture

Status: Engineering kickoff / draft
Owner: IRRÉEL
Deployment decision: Hybrid, subject to provider verification

## Product boundary

IRRÉEL MAIL is an independent email service within the wider IRRÉEL ecosystem. It may integrate with shared IRRÉEL identity and design systems through documented interfaces, but its mail transport, mailbox storage, security controls, and operational access remain separately controlled.

## Domains

- Primary address domain: irreel.online
- Secondary address domain: mail.irreel.online

Both address domains are intended to deliver into the same user mailbox where configured. The service must preserve the recipient address used for each delivered message.

## Service interfaces

- Web application and account interface
- JMAP application API
- IMAP for compatible external clients
- Authenticated SMTP submission
- SMTP transport for server-to-server delivery

## Initial mail components

- Postfix: SMTP transport and submission
- Dovecot: mailbox access and delivery integration
- Rspamd: spam and abuse filtering, authentication checks, DKIM signing
- PostgreSQL: account, address, provisioning, and subscription metadata
- Mail storage: isolated mailbox data store with encrypted backups

The application must use a stable mailbox API. It must not depend on direct access to mail-server internals.

## Hosting topology

- South Africa: intended primary service region
- International region: intended recovery and secondary-MX capability

The international secondary MX is initially a queue-and-forward system, not an independently writable mailbox cluster. Avoid split-brain mailbox writes. Recovery procedures must separately test temporary delivery continuity, mailbox data restoration, and full service restoration.

## Privacy and security principles

- No advertising-based inbox profiling and no sale of user data.
- TLS for network connections and encryption for storage and backups.
- Least-privilege service access and isolated operational credentials.
- MFA, rate limits, abuse controls, sender ownership checks, and mailbox isolation.
- NEXUS may monitor service health and aggregate operational metrics; it has no default access to message contents or private keys.
- Standard email does not provide universal end-to-end encryption. E2EE must be clearly labelled and only claimed where the recipient path supports it.

## Public repository rule

This repository is currently public. Do not commit credentials, private keys, real server addresses, private inventories, account identifiers, recovery codes, or sensitive incident details. Production inventories and secrets belong in a restricted system.

## Launch gates

Public registration remains disabled until external delivery, inbound delivery, DNS authentication, open-relay prevention, mailbox isolation, backup restoration, abuse response, account recovery, privacy documentation, and independent security review have passed.
