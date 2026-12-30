# IRRÉEL Network — Economic Design

**Version:** 0.1  
**Status:** Research specification; no monetary parameters approved

## 1. Purpose

The native asset is intended to coordinate network security and economic activity. It is not designed solely as a speculative instrument.

Potential functions:
- payment of protocol transaction fees;
- validator bonding and delegated staking;
- protocol-defined validator and delegator rewards;
- governance participation;
- payments in applications that explicitly support the asset;
- settlement for network-native services where appropriate.

## 2. Parameters intentionally unset

| Parameter | Status |
|---|---|
| Asset name and ticker | Undecided |
| Base denomination and decimals | Undecided |
| Maximum supply | Undecided |
| Genesis supply | Undecided |
| Genesis distribution | Undecided |
| Issuance / inflation schedule | Undecided |
| Fee model | Undecided |
| Validator commission bounds | Undecided |
| Staking requirements | Undecided |
| Unbonding period | Undecided |
| Treasury share | Undecided |
| Slashing rates | Undecided |

## 3. Models to simulate

A. Fixed or capped supply with security funded primarily through transaction fees.

B. Inflationary issuance with a defined, potentially declining issuance schedule.

C. Adaptive issuance tied to measurable security and staking conditions, with strict bounds and governance controls.

Do not select a model based on token-price narratives. Evaluate security budget, validator operating costs, user fee burden, distribution fairness, and long-term sustainability.

## 4. Required simulations

Model at least:
- low, medium, and high transaction demand;
- validator count and stake concentration;
- different staking participation rates;
- validator operating costs and commission;
- asset distribution concentration;
- fee volatility and congestion;
- treasury inflows and outflows;
- adversarial governance and stake accumulation;
- prolonged low-fee conditions;
- validator exit and correlated downtime.

Publish assumptions, source code, reproducible outputs, and sensitivity analysis.

## 5. Genesis distribution principles

Any genesis allocation proposal must publish:
- recipient categories and percentages;
- vesting and lock-up terms;
- treasury custody and spending controls;
- contributor compensation terms;
- validator bootstrap arrangements;
- conflict-of-interest disclosures;
- independent review and approval process.

No undisclosed allocations or retroactive changes.

## 6. Fee principles

Fees should be predictable enough for applications while reflecting network resource usage and protecting against spam. Evaluate minimum fees, dynamic congestion pricing, fee grants or sponsorship, and application-specific payment flows.

Do not promise that every application must expose users directly to token volatility. Any sponsored-fee or abstraction layer must remain transparent about who pays and how the transaction is authorized.

## 7. Treasury principles

Treasury spending should be proposal-based, publicly auditable, bounded by protocol rules, and reported in both asset units and a clearly disclosed reference valuation where appropriate.

Separate protocol treasury funds from commercial company revenue and customer funds.

## 8. Decision gate

No monetary parameter becomes a genesis parameter until:
1. simulations are reproducible;
2. assumptions are reviewed;
3. economic attack scenarios are documented;
4. security implications are evaluated;
5. legal and tax implications are reviewed;
6. the final proposal receives explicit authorization through the project's documented decision process.
