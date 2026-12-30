# IRRÉEL Network — Security and Threat Model

**Version:** 0.1  
**Status:** Initial threat model; requires specialist review

## 1. Security objectives

- Preserve consensus safety under documented assumptions.
- Maintain liveness when network and validator conditions permit.
- Prevent unauthorized asset creation or movement.
- Protect validator and application signing keys.
- Make upgrades and treasury actions auditable.
- Recover safely from infrastructure failures.
- Minimize sensitive data stored on-chain.

## 2. Threat actors and failure modes

- malicious or compromised validators;
- concentration of stake or validator operators;
- consensus-key theft or double-signing;
- cloud, DNS, network, or hosting-provider outages;
- malicious or compromised software dependencies;
- application-level vulnerabilities;
- governance bribery, capture, or low participation;
- treasury key compromise;
- RPC manipulation or censorship;
- software upgrade failure;
- bridge and interoperability exploits;
- social engineering and supply-chain compromise.

## 3. Validator key management

- Separate consensus keys from account and operational keys.
- Never commit keys, seed phrases, credentials, or private configuration to source control.
- Use hardened hosts, least-privilege access, secure backups, and documented rotation.
- Evaluate HSM or remote signer support for production validators.
- Prevent duplicate signing by the same validator identity.
- Document recovery and incident procedures before public testnet.

## 4. Consensus and network security

Test:
- validator crash and restart;
- delayed, dropped, and partitioned network traffic;
- more than one-third voting power unavailable;
- malicious proposal and vote behaviour;
- validator-set changes;
- correlated provider outages;
- state-sync and snapshot integrity;
- chain halt and coordinated recovery.

Never claim the chain can safely finalize blocks when consensus assumptions are violated.

## 5. Application and protocol security

- Use maintained standard modules where possible.
- Require code review and automated tests.
- Fuzz transaction decoding and state transitions.
- Test arithmetic, authorization, replay protection, and upgrade migrations.
- Maintain dependency and software-bill-of-materials records.
- Publish responsible vulnerability disclosure procedures.
- Commission independent audits before mainnet.

## 6. Infrastructure security

- Distribute validators across independent operators and providers.
- Protect RPC endpoints from abuse.
- Monitor consensus participation, peer health, disk, memory, and network conditions.
- Maintain encrypted backups and tested restore procedures.
- Keep archive and public RPC infrastructure separate from validator signing hosts.
- Publish incident status and postmortems.

## 7. Launch security gates

Mainnet requires independent review of consensus configuration, application code, key management, genesis reproducibility, economic attack surfaces, governance, upgrade process, and recovery plans.

A successful testnet is not a security audit and does not establish production readiness.
