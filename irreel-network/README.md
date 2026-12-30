# IRRÉEL Network

Independent Layer 1 blockchain engineering workspace.

> This directory is intentionally isolated from the existing repository contents. It is the home of the IRRÉEL Network protocol, specifications, implementation, infrastructure, and tests.

## Status

**Stage:** Protocol specification and engineering bootstrap  
**Specification:** v0.1 (provisional)  
**Network:** Independent Layer 1  
**Consensus:** CometBFT Byzantine Fault Tolerant consensus  
**Consensus economics:** Native Proof of Stake  
**Framework direction:** Cosmos SDK, with Cosmos EVM and IBC evaluated as integration components  
**Validator participation:** Public and permissionless, subject to protocol-defined technical and economic rules  
**Native asset:** Required; denomination, ticker, supply, and issuance remain undecided

## Directory map

- `docs/` — protocol, economics, governance, and security specifications
- `chain/` — blockchain application implementation (not yet bootstrapped)
- `genesis/` — genesis configuration and reproducible network setup
- `validator/` — validator operations and onboarding
- `infrastructure/` — node deployment, observability, and recovery
- `tests/` — protocol, integration, and adversarial tests

## Engineering rules

1. Existing files elsewhere in the parent repository are outside this project's scope.
2. No production private keys, seed phrases, credentials, or secrets belong in this repository.
3. Monetary and governance parameters remain provisional until simulation, review, and explicit approval.
4. Use established, maintained consensus implementations; do not invent a new consensus algorithm for branding.
5. Pin and test a mutually compatible dependency set before implementation.
6. No mainnet launch or public asset issuance before independent security, economic, and legal review.

## First milestone

Build a reproducible local three-node network that produces blocks, processes transactions, and demonstrates consistent replicated state.

See [Protocol Specification](docs/IRREEL_PROTOCOL.md) for the initial design.
