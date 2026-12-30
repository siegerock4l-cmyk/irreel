# IRRÉEL Network — Protocol Specification

**Document:** IRRÉEL Protocol Specification  
**Version:** 0.1  
**Status:** Initial proposal; not a production protocol  
**Scope:** Network identity, architecture, consensus, state, and protocol boundaries

## 1. Purpose

IRRÉEL Network is intended to be an independent public Layer 1 supporting a broad digital economy: identity references, creator participation, commerce, payments, application infrastructure, and protocol-native economic coordination.

The network must be capable of operating independently of the IRRÉEL website, any single application, and NEXUS.

## 2. Founding decisions

- Network purpose: integrated digital infrastructure, culture, identity, commerce, and economics.
- Validator participation: public and permissionless, subject to deterministic protocol rules.
- Native asset: an economic asset used for fees, staking, validator incentives, governance, and supported payments.
- Protocol direction: open-source, independently verifiable, and designed for operation by distributed node operators.
- NEXUS: an optional operational intelligence and coordination layer; it has no privileged consensus authority.

## 3. Provisional network identity

| Field | Value |
|---|---|
| Network name | IRRÉEL Network |
| Network class | Independent Layer 1 |
| Proposed chain ID | irreel-1 (provisional; reserve only after collision review) |
| Consensus engine | CometBFT |
| Consensus model | Byzantine Fault Tolerant Proof of Stake |
| Application framework | Cosmos SDK |
| EVM compatibility | Evaluate Cosmos EVM as an execution component |
| Interoperability | Evaluate IBC; enable only after security review |
| Source model | Open-source |

Chain ID, address prefixes, denomination, genesis time, and protocol version must be finalized before a public testnet genesis is published.

## 4. Architecture

The system is divided into the following layers:

1. **Application layer:** wallets, explorer, RPC services, creator tools, commerce, identity clients, and developer interfaces.
2. **Execution layer:** deterministic state transition logic and application modules.
3. **Consensus layer:** CometBFT validators agree on ordered blocks and application state transitions.
4. **Economic layer:** native asset, fees, staking, issuance, slashing, and treasury accounting.
5. **Governance layer:** proposals, voting, parameter changes, and upgrade coordination.
6. **Infrastructure layer:** validators, full nodes, archive nodes, monitoring, backups, and public endpoints.

Personal information, private messages, media files, and ordinary application records should generally remain off-chain. The chain should store only the data and proofs needed for shared verification and protocol enforcement.

## 5. Consensus and validators

The initial design uses CometBFT with native Proof of Stake validator selection.

- Anyone may operate a validator if they satisfy published protocol requirements.
- Active-set selection is determined by bonded stake and protocol rules, not private admission.
- Validators sign proposals and votes using protected consensus keys.
- The protocol must define delegation, unbonding, commission, rewards, downtime handling, and slashing.
- Validator identities, voting power, uptime, and protocol penalties must be publicly inspectable.
- Hosting and operator concentration must be monitored.

CometBFT safety depends on the Byzantine voting-power assumptions of the protocol. More than one-third of voting power unavailable or malicious can prevent progress; the system must not claim safety outside its documented assumptions.

Initial testnet targets (not guarantees): 3 local development nodes, 4–7 controlled testnet nodes, then 10–20 public testnet validators. Mainnet validator targets follow security and decentralization review.

## 6. Application modules

Prefer maintained standard modules where they meet requirements. Custom modules must be justified by a written requirement and security review.

| Capability | Initial approach |
|---|---|
| Accounts and balances | Standard SDK account/bank functionality |
| Staking and delegation | Standard SDK staking functionality |
| Governance | Standard SDK governance, extended only when necessary |
| Slashing | Standard SDK slashing functionality |
| Fee handling | Standard SDK fee mechanisms, configured for the network |
| Treasury | Community-pool / distribution primitives plus reviewed extensions |
| Identity references | Custom module only after data and privacy model is specified |
| Commerce | Defer custom on-chain commerce logic until use cases are defined |
| Digital ownership | Evaluate existing token standards and modules before custom code |
| EVM execution | Evaluate Cosmos EVM compatibility and maintenance status |
| Interoperability | IBC after independent review |

The module list is a capability map, not a commitment to implement every function as a bespoke module.

## 7. Native asset

The network requires a native asset for transaction fees and Proof of Stake security. Its name, ticker, base denomination, decimal precision, maximum supply, issuance curve, genesis distribution, and launch method are **undecided**.

No token sale, public promise of returns, fixed yield, or speculative price target is part of this specification.

Economic parameters require simulation, independent review, legal assessment, and explicit approval before genesis.

## 8. Governance

On-chain governance should support protocol proposals, parameter changes, software upgrade coordination, and treasury decisions.

Governance design must address:
- proposal deposits and spam resistance;
- voting period and quorum;
- approval and veto thresholds;
- delegation and validator voting;
- timelocks and upgrade delays;
- emergency response boundaries;
- treasury transparency and spending controls;
- conflicts of interest and public disclosure.

Staking-weighted voting is not the only possible governance mechanism. Concentration and capture risks must be modelled before final parameters are selected.

## 9. Independence and trust boundaries

- No single website, RPC provider, cloud account, or company server may be required for consensus.
- Validators should be independently operated across providers and jurisdictions.
- NEXUS may observe, analyse, and propose actions but must not possess unilateral protocol privileges.
- Application signing keys and validator consensus keys must be isolated.
- Upgrade and emergency powers must be explicit, limited, logged, and subject to published controls.
- Protocol source, release artifacts, genesis files, and checksums must be publicly verifiable.

## 10. Compatibility and release management

Select exact SDK, CometBFT, EVM, and IBC versions only after checking official compatibility matrices and maintenance status. Pin versions and checksums. Record the supported toolchain and reproduce builds in CI.

Do not combine independently selected latest versions without compatibility testing.

## 11. Launch gates

A public mainnet must not launch until:
1. deterministic local multi-node tests pass;
2. validator onboarding and key management are documented;
3. economic simulations and parameter review are complete;
4. consensus and application security reviews are complete;
5. recovery, upgrade, and incident exercises pass;
6. legal review of asset issuance and related services is complete;
7. genesis and distribution are independently reproducible;
8. public documentation and monitoring are available.

## 12. Open decisions

- final chain ID and address prefix;
- native asset name, ticker, and base denomination;
- supply and issuance model;
- genesis distribution;
- staking and unbonding parameters;
- active validator-set policy;
- fee market and fee denomination;
- governance thresholds and emergency controls;
- EVM and IBC activation scope;
- legal and organizational stewardship model.

These decisions remain open intentionally.
