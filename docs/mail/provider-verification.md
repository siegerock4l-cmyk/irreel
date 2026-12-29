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
