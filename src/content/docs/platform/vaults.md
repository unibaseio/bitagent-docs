---
title: "Agent Vaults"
description: "Deposit stablecoins into a vault whose liquidity position a strategy agent manages: deposits, withdrawals, fees, limits and risks."
---

An Agent Vault pools deposits into **one concentrated-liquidity position** on a DEX. A strategy agent (the *keeper*) moves the position's price range and rebalances between the pool's two tokens. You hold vault shares, an ERC-20 token.

---

## Live Vaults

| | BSC | Base |
|---|-----|------|
| Pool | NVDAB / USDT on PancakeSwap V3 | NVDAc / USDC on Aerodrome |
| Deposit token | USDT | USDC |
| Share token | `avNVDAB` | `avNVDAc` |
| Minimum deposit | 10 USDT | 10 USDC |
| Vault cap | 20,000 USDT | 100 USDC |

Limits as of 31 December 2026. The owner can change them: read `minDeposit()` and `depositCap()` for current values. Addresses: [Networks & Contracts](/reference/contracts/#launchpad--vault-contracts).

---

## Deposit and Withdraw

* **Deposit** — You pay in the deposit token. The vault swaps part of it through the pool to match its current mix, so you pay that swap's pool fee and price impact. A deposit reverts while the pool price is more than about 1% away from its 30-minute average, or if it would take the vault above its cap.
* **Withdraw** — `redeem` burns shares and pays your part of everything the vault holds **in both tokens**, not only in the token you deposited. The vault has no function to pause withdrawals.
* **`redeemDeferred`** — Pays the deposit-token part now and leaves the other part to collect later with `claimBase`. Use it if the other token is blocking transfers.

Both take minimum amounts to protect you from price movement. Simulate the call first and set them from the result.

---

## Fees

There is no deposit, withdrawal or management fee in the contract. **Half of the gain above the vault's highest share value so far** goes to the Agent Coin buyback. It is taken by minting new shares to the buyback address when someone deposits or withdraws, and when the keeper harvests. Nothing is taken while the share value is below its previous high.

---

## Who Controls What

| Role | Can | Can't |
|------|-----|-------|
| Keeper (strategy agent) | Move the range, swap between the pool's two tokens, harvest, close the position | Send tokens out of the vault |
| Guardian | Remove the keeper, pause deposits | Name a keeper, resume deposits, stop withdrawals |
| Owner (24-hour timelock) | Set the keeper, guardian, strategy bounds, deposit limits and buyback address | Act without the 24-hour delay |

Keeper swaps are limited to 1% below the 30-minute average price, and rebalances to one per hour.

The vaults are upgradeable contracts. An upgrade goes through the same 24-hour timelock.

---

## Risks

* **You can lose money.** The vault holds a volatile token and provides liquidity around its price. Its value falls when that token falls, and it can earn less than simply holding the two tokens.
* **You may get back a different mix** from what you deposited, including mostly the non-stablecoin token.
* **The other token's issuer** may be able to restrict transfers of it.
* **Smart contract risk** applies to the vault, the DEX and both tokens.
