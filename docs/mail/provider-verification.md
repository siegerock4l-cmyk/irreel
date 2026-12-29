# IRRÉEL MAIL — Hosting Provider Verification

Status: Pending provider/account identification
Primary region: South Africa
Recovery region: International

No provider is approved until the checks below are evidenced in writing or tested on an account.

## South African primary requirements

- [ ] Existing hosting account and account owner identified
- [ ] Dedicated VPS or bare-metal option available
- [ ] Static public IPv4 address
- [ ] Outbound TCP port 25 permitted (not merely inbound)
- [ ] Provider can configure reverse DNS/PTR
- [ ] IPv6 availability and reverse DNS policy confirmed, or IPv6 disabled initially
- [ ] Disk type, usable capacity, IOPS, and expansion path documented
- [ ] Snapshot and independent backup options documented
- [ ] Network capacity, traffic allowance, and bandwidth charges documented
- [ ] Abuse policy permits operating a public email provider
- [ ] Support escalation and outage response documented
- [ ] Region and data-processing terms reviewed

## International recovery requirements

- [ ] Existing account and region identified
- [ ] SMTP port 25 permitted
- [ ] Static IP and PTR support confirmed
- [ ] Secondary MX queueing supported
- [ ] Encrypted off-site backup storage available
- [ ] Restore path and expected recovery time tested
- [ ] Cross-border data transfer and retention implications reviewed

## Email deliverability checks

- [ ] Provider confirms no outbound SMTP block or provides a documented unblock process
- [ ] PTR hostname matches the sending host
- [ ] Forward DNS resolves correctly
- [ ] IP reputation and prior-use history checked
- [ ] Provider accepts the intended public-mail-service use case
- [ ] Rate limits and abuse escalation requirements understood

## Candidate record

| Field | Value |
|---|---|
| Provider | Pending |
| Account / plan | Pending |
| Primary region | South Africa |
| Server IP | Do not record in this public repository |
| Port 25 outbound | Pending |
| PTR support | Pending |
| Backup | Pending |
| Public mail-service approval | Pending |
| Decision | Not approved |

## Decision rule

Do not deploy production mail transport until port 25, static IP, PTR, provider policy, storage, backup, and abuse handling are confirmed. A web-hosting or serverless plan is not a substitute for dedicated SMTP infrastructure.


## Public research update — 2026-12-30

### Existing infrastructure status

- No production VPS or dedicated mail-hosting account has been verified.
- Vercel is available for web application deployment, but is not a mail transport host.
- Cloudflare is already authoritative for `irreel.online`. The connected domain configuration reports:
  - `walt.ns.cloudflare.com`
  - `aurora.ns.cloudflare.com`
- No mail DNS records have been changed.

### South African candidate: Rackzar

Public product and FAQ information indicates:
- South African VPS locations include Johannesburg and Cape Town.
- Dedicated IPv4, root access, and a PTR editor are advertised.
- VPS plans advertise SMTP port 25 support.
- A weekly VPS backup slot is advertised.
- Published standard VPS pricing starts at R199/month for a 2 vCPU / 4 GB / 60 GB NVMe configuration; storage VPS options are also available.

Important qualification:
- Rackzar's legal information says it does not guarantee email deliverability from directly assigned server IPs and encourages use of a reputable outbound SMTP relay.
- Public product pages do not establish that Rackzar has approved IRRÉEL's intended use as a public mailbox provider at the required scale.

Candidate status: **Best South African VPS candidate for a technical qualification call; not approved and not purchased.**

Before selection, obtain written confirmation of:
1. Permission to operate a public email service with user mailboxes.
2. Outbound TCP 25 policy and any volume/rate restrictions.
3. Dedicated IPv4 allocation and PTR control.
4. IP reputation / replacement policy.
5. Backup retention and restore procedure.
6. Abuse complaint handling and suspension policy.
7. Available international backup or private-network options.

### Other candidate: Web Telecom Services

Their VPS page advertises dedicated IPv4 and reverse DNS on eligible plans, and outbound port 25 opening on request. This remains a secondary candidate pending confirmation of public email provider use.

### International backup

No international backup provider/account is confirmed. Do not select AWS, Hetzner, or Oracle Cloud solely because an account exists; confirm outbound SMTP restrictions, data residency, backup durability, and recovery costs first.
