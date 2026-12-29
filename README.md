# IRRÉEL

IRRÉEL is an independent digital institution and platform.

## IRRÉEL MAIL

IRRÉEL MAIL is being developed as a separately deployable email service within the IRRÉEL ecosystem.

Initial engineering decisions:
- Hybrid deployment, with South Africa as the intended primary region and an international recovery region.
- Address domains: `@irreel.online` and `@mail.irreel.online`.
- Cloudflare is the intended DNS manager.
- Public registration only after delivery, security, recovery, privacy, and abuse-readiness testing.

### Engineering documents

- [Initial architecture](docs/mail/architecture.md)
- [Hosting provider verification](docs/mail/provider-verification.md)
- [ADR-0001: Service boundary](docs/mail/adr-0001-service-boundary.md)

## Security notice

This repository is public. Never commit credentials, private keys, server IPs, production inventories, recovery codes, or private customer data. Keep production secrets and restricted operational configuration in a private system.
