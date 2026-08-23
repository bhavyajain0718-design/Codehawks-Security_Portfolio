---
title: Thunder Loan Audit Report
author: Bhavya Jain
date: August 18, 2026
header-includes:
  - \usepackage{titling}
  - \usepackage{graphicx}
---

\begin{titlepage}
    \centering
    \begin{figure}[h]
        \centering
        \includegraphics[width=0.5\textwidth]{logo.pdf}
    \end{figure}
    \vspace*{2cm}
    {\Huge\bfseries Protocol Audit Report\par}
    \vspace{1cm}
    {\Large Version 1.0\par}
    \vspace{2cm}
    {\Large\itshape Bhavya Jain\par}
    \vfill
    {\large \today\par}
\end{titlepage}

\maketitle

<!-- Your report starts here! -->

Prepared by: Bhavya Jain
Lead Auditors:
- Bhavya Jain

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Protocol Summary](#protocol-summary)
- [Disclaimer](#disclaimer)
- [Risk Classification](#risk-classification)
- [Audit Details](#audit-details)
  - [Scope](#scope)
  - [Roles](#roles)
- [Executive Summary](#executive-summary)
  - [Issues found](#issues-found)
- [Findings](#findings)
- [High](#high)
  - [\[H-1\] Storage Layout Mismatch - due to modification of state variales which potentially corrupts the subsequent state](#h-1-storage-layout-mismatch---due-to-modification-of-state-variales-which-potentially-corrupts-the-subsequent-state)
  - [\[H-2\] Erroneous `AssetToken::updateExchangeRate` call in `ThunderLoan::deposit` inflates the exchange rate with no backing, making the protocol insolvent](#h-2-erroneous-assettokenupdateexchangerate-call-in-thunderloandeposit-inflates-the-exchange-rate-with-no-backing-making-the-protocol-insolvent)
  - [\[H-3\] `ThunderLoan::setAllowedToken` permanently strands LP funds when a token is disabled](#h-3-thunderloansetallowedtoken-permanently-strands-lp-funds-when-a-token-is-disabled)
- [Medium](#medium)
  - [\[M-1\] `OracleUpgradeable::getPriceInWeth` relies on TSwap's manipulable spot price, allowing flash-loan fee manipulation](#m-1-oracleupgradeablegetpriceinweth-relies-on-tswaps-manipulable-spot-price-allowing-flash-loan-fee-manipulation)
  - [\[M-2\] Centralization risk — a single owner key can arbitrarily change the flash-loan fee and upgrade the entire protocol with no delay or cap](#m-2-centralization-risk--a-single-owner-key-can-arbitrarily-change-the-flash-loan-fee-and-upgrade-the-entire-protocol-with-no-delay-or-cap)
- [Low](#low)
  - [\[L-1\] `ThunderLoan::flashloan` has no reentrancy guard and no restriction on which tokens can be listed](#l-1-thunderloanflashloan-has-no-reentrancy-guard-and-no-restriction-on-which-tokens-can-be-listed)
  - [\[L-2\] `ThunderLoan::repay` does not itself account for the fee, relying entirely on `flashloan`'s balance check](#l-2-thunderloanrepay-does-not-itself-account-for-the-fee-relying-entirely-on-flashloans-balance-check)
- [Informational](#informational)
  - [\[I-1\] `Deposit` event emitted before state is finalized](#i-1-deposit-event-emitted-before-state-is-finalized)
  - [\[I-2\] `IThunderLoan` interface is dead code and can drift from the implementation](#i-2-ithunderloan-interface-is-dead-code-and-can-drift-from-the-implementation)
- [Gas](#gas)
  - [\[G-1\] `ThunderLoan::s_feePrecision` could be declared `constant`](#g-1-thunderloans_feeprecision-could-be-declared-constant)

# Protocol Summary

Thunder Loan is a flash loan protocol built on top of TSwap. Liquidity providers deposit an approved ERC20 token into the protocol and receive an `AssetToken` representing their share of the pool at the current exchange rate. Borrowers can then take out a flash loan of that token — as long as they repay the borrowed amount plus a fee within the same transaction — with the fee accruing to LPs by raising the `AssetToken` exchange rate. The fee is priced off of a TSwap pool's spot price via `OracleUpgradeable`. The protocol is deployed behind a UUPS proxy so the owner can upgrade the implementation (`ThunderLoanUpgraded.sol` is the proposed upgraded implementation reviewed as part of this audit).

# Disclaimer

Bhavya Jain makes all effort to find as many vulnerabilities in the code in the given time period, but holds no responsibilities for the findings provided in this document. A security audit by the team is not an endorsement of the underlying business or product. The audit was time-boxed and the review of the code was solely on the security aspects of the Solidity implementation of the contracts.

# Risk Classification

|            |        | Impact |        |     |
| ---------- | ------ | ------ | ------ | --- |
|            |        | High   | Medium | Low |
|            | High   | H      | H/M    | M   |
| Likelihood | Medium | H/M    | M      | M/L |
|            | Low    | M      | M/L    | L   |

We use the [CodeHawks](https://docs.codehawks.com/hawks-auditors/how-to-evaluate-a-finding-severity) severity matrix to determine severity. See the documentation for more details.

# Audit Details

**Audit Date:** August 18, 2026

**Commit Hash:**
```
68be645621ebba1b376e74c746a1bdfa72d7f57a
```

## Scope

The following contracts were in scope for this audit:

```
src/
|-- interfaces
|   |-- IFlashLoanReceiver.sol
|   |-- IPoolFactory.sol
|   |-- ITSwapPool.sol
|   `-- IThunderLoan.sol
|-- protocol
|   |-- AssetToken.sol
|   |-- OracleUpgradeable.sol
|   `-- ThunderLoan.sol
`-- upgradedProtocol
    `-- ThunderLoanUpgraded.sol
```

## Roles

| Role                    | Description                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------------------------- |
| Owner                   | Deploys and upgrades the protocol, sets which tokens are allowed, and sets the flash loan fee.  |
| Liquidity Provider (LP) | Deposits an allowed token to receive `AssetToken` shares, and redeems them for the underlying.  |
| Flash Loan Receiver     | Any contract implementing `IFlashLoanReceiver` that borrows and repays a flash loan atomically. |

# Executive Summary

This audit reviewed the Thunder Loan flash loan protocol and its proposed upgraded implementation. The review surfaced three High severity issues (a storage-layout collision introduced by the upgrade, an exchange-rate accounting bug in `deposit()` that makes the protocol insolvent, and a way for the owner to permanently strand LP funds when disabling a token), alongside oracle-manipulation and centralization risks, missing reentrancy hardening, and several lower-severity and gas findings.

## Issues found

| Severity      | Count  |
| ------------- | ------ |
| High          | 3      |
| Medium        | 2      |
| Low           | 2      |
| Informational | 2      |
| Gas           | 1      |
| **Total**     | **10** |

# Findings

# High

## [H-1] Storage Layout Mismatch - due to modification of state variales which potentially corrupts the subsequent state

**Severity:** High

**Description:**
The upgraded implementation removes `ThunderLoan.sol::s_feePrecision` from storage and replaces it with a constant, causing subsequent state variables to shift into storage slots previously occupied by different variables. Because the proxy retains the V1 storage layout across upgrades, ThunderLoanUpgraded interprets existing state using incompatible slots, causing `ThunderLoanUpgraded.sol::s_flashLoanFee` to read the previous `ThunderLoan.sol::s_feePrecision` value and potentially corrupting subsequent state such as `ThunderLoanUpgraded.sol::s_currentlyFlashLoaning`.

<details><summary>Visual Layout</summary>

```
V1
+---------------------+
| s_feePrecision      | <- storage slot 0
+---------------------+
| s_flashLoanFee      | <- storage slot 1
+---------------------+
| s_currently      | <- storage slot 2
+---------------------+

           DOWN UPGRADE

V2
+---------------------+
| s_flashLoanFee      | <- now reads V1's old feePrecision slot (!)
+---------------------+
| s_currently      | <- shifted
+---------------------+

FEE_PRECISION = 1e18   <- constant, no slot
```

</details>

**Impact:**
The storage layout mismatch causes ThunderLoanUpgraded to interpret existing proxy state incorrectly. In particular, `ThunderLoanUpgraded.sol::s_flashLoanFee` reads the previous `ThunderLoan.sol::s_feePrecision` value (1e18) instead of the configured fee (3e15), changing the flash-loan fee from 0.3% to 100%. Subsequent state variables are also shifted, potentially corrupting protocol state and breaking flash-loan functionality.

**Proof of Concept:**
Add the following test in the `BaseTest.t.sol`:

1. import the `ThunderLoanUpgraded.sol` contract
```diff
+ import { ThunderLoanUpgraded } from "../../src/upgradedProtocol ThunderLoanUpgraded.sol";
```
2. add the following test:
```diff
+    // @audit-poc: upgrading to ThunderLoanUpgraded shifts storage slots, so
+    // s_flashLoanFee ends up reading the old s_feePrecision slot (1e18) instead of 3e15.
+    function testStorageCollisionAfterUpgrade() public {
+        assertEq(thunderLoan.getFee(), 3e15);
+
+        ThunderLoanUpgraded upgraded = new ThunderLoanUpgraded();
+        thunderLoan.upgradeTo(address(upgraded));
+
+        assertEq(thunderLoan.getFee(), 1e18);
+   }
```

Hence this cleary implies that the `ThunderLoanUpgraded.sol::s_flashLoanFee` is changed to 100% which was `ThunderLoan.sol::s_feePrecision` from the previous version of the code.

**Recommended Mitigation:**
Preserve the storage layout of the original ThunderLoan implementation when deploying ThunderLoanUpgraded. Do not remove, reorder, or change the type of existing storage variables. Since `ThunderLoanUpgraded.sol::s_flashLoanFee` occupies a storage slot in the original implementation, retain a placeholder variable in the upgraded implementation so that `ThunderLoanUpgraded.sol::s_flashLoanFee` and all subsequent state variables remain in their original storage slots.

1. Append Only: Always add new state variables strictly at the end of the existing storage layout
2. Automated Checks: Integrate upgrade safety plugins like `https://docs.openzeppelin.com/upgrades-plugins/api-core` into your CI/CD pipeline to automatically flag storage layout violations on every pull request.

---

## [H-2] Erroneous `AssetToken::updateExchangeRate` call in `ThunderLoan::deposit` inflates the exchange rate with no backing, making the protocol insolvent

**Severity:** High

**Description:**
In `ThunderLoan.sol::deposit()`, after minting `assetToken` shares to the depositor at the current exchange rate, the function calls `assetToken.updateExchangeRate(calculatedFee)` using `getCalculatedFee(token, amount)` — the exact same formula used to price a *flash loan* fee. A plain deposit is not a flash loan and pays no fee, yet this call raises `AssetToken.sol::s_exchangeRate` for every `AssetToken` holder as if a fee of that size had just been paid into the pool.

No extra underlying tokens are ever transferred in to back that increase — `deposit()`'s only transfer is `token.safeTransferFrom(msg.sender, address(assetToken), amount)`, i.e. exactly the deposited amount, never `amount + fee`. So immediately after any deposit, the value the protocol believes it owes LPs (`s_exchangeRate * totalSupply / EXCHANGE_RATE_PRECISION`) exceeds what `AssetToken` actually holds (`token.balanceOf(address(assetToken))`) by exactly `calculatedFee` — and this gap grows with every subsequent deposit.

**Impact:**
- Insolvency: the protocol's internal accounting (exchange rate × supply) diverges from the real token balance backing it.
- Denial of service on `redeem()`: LPs — including the very first depositor — can be unable to withdraw their full balance, because `AssetToken::transferUnderlyingTo` reverts once the requested amount exceeds the contract's real balance.
- Fee-skimming between LPs: because the inflated exchange rate is shared across the whole `AssetToken` supply, a "just-in-time" LP who deposits right before a real flash-loan fee lands, then redeems right after, walks away with a share of value that should belong to LPs who supplied liquidity earlier, diluting long-term depositors.

**Proof of Concept:**
Add the following test to `ThunderLoanTest.t.sol` (uses the existing `setAllowedToken` modifier and `AMOUNT`/`liquidityProvider` fixtures):

```diff
+    function testDepositInflatesExchangeRateBeyondBacking() public setAllowedToken {
+        tokenA.mint(liquidityProvider, AMOUNT);
+
+        vm.startPrank(liquidityProvider);
+        tokenA.approve(address(thunderLoan), AMOUNT);
+        thunderLoan.deposit(tokenA, AMOUNT);
+
+        // deposit()'s own updateExchangeRate() call inflated s_exchangeRate by
+        // `calculatedFee`, but AssetToken never received that extra underlying —
+        // so redeeming everything back reverts.
+        vm.expectRevert();
+        thunderLoan.redeem(tokenA, type(uint256).max);
+        vm.stopPrank();
+    }
```

Walking through the numbers with `AMOUNT = 10e18`, mock price `= 1e18`, `s_flashLoanFee = 3e15`, `s_feePrecision = 1e18`:
1. `calculatedFee = 10e18 * 1e18 / 1e18 * 3e15 / 1e18 = 0.03e18`.
2. After minting, `totalSupply = 10e18`, so `newExchangeRate = 1e18 * (10e18 + 0.03e18) / 10e18 = 1.003e18`.
3. On a full redeem, the LP is owed `10e18 * 1.003e18 / 1e18 = 10.03e18` underlying.
4. `AssetToken`'s real balance is only the `10e18` that was actually deposited.
5. `redeem()` → `transferUnderlyingTo` → `safeTransfer(10.03e18)` on a contract holding `10e18` → reverts.

**Recommended Mitigation:**
Remove the `getCalculatedFee`/`updateExchangeRate` call from `deposit()` entirely — a deposit should only mint shares at the current exchange rate. The exchange rate should increase only when a real fee is actually paid into the `AssetToken`, i.e. inside `flashloan()`. This is exactly what `ThunderLoanUpgraded.sol::deposit()` already does — confirm this fix is preserved in the deployed implementation.

```diff
 function deposit(IERC20 token, uint256 amount) external revertIfZero(amount) revertIfNotAllowedToken(token) {
     AssetToken assetToken = s_tokenToAssetToken[token];
     uint256 exchangeRate = assetToken.getExchangeRate();
     uint256 mintAmount = (amount * assetToken.EXCHANGE_RATE_PRECISION()) / exchangeRate;
     emit Deposit(msg.sender, token, amount);
     assetToken.mint(msg.sender, mintAmount);
-    uint256 calculatedFee = getCalculatedFee(token, amount);
-    assetToken.updateExchangeRate(calculatedFee);
     token.safeTransferFrom(msg.sender, address(assetToken), amount);
 }
```

---

## [H-3] `ThunderLoan::setAllowedToken` permanently strands LP funds when a token is disabled

**Severity:** High

**Description:**
`setAllowedToken(token, false)` executes `delete s_tokenToAssetToken[token]` — the *only* pointer `ThunderLoan` keeps to that token's `AssetToken` contract. Every underlying token deposited by LPs remains sitting inside that `AssetToken`, but `redeem()` (and every other entry point) is gated by the `revertIfNotAllowedToken(token)` modifier, i.e. `isAllowedToken(token) == (s_tokenToAssetToken[token] != address(0))`. Once the mapping entry is deleted, `isAllowedToken` returns `false` and LPs can no longer call `redeem()` for that token.

Re-enabling the token via `setAllowedToken(token, true)` does not fix this: it deploys a **brand new** `AssetToken` (`new AssetToken()`) with fresh state (`totalSupply == 0`, `s_exchangeRate == STARTING_EXCHANGE_RATE`) and repoints `s_tokenToAssetToken[token]` at that new contract. The old `AssetToken` — and every underlying token and LP share balance inside it — is permanently orphaned: `AssetToken.mint`/`burn`/`transferUnderlyingTo` are `onlyThunderLoan`-gated, so nothing outside `ThunderLoan.redeem()` can move those funds, and `ThunderLoan.redeem()` can never be routed to the old contract again.

**Impact:**
A single `onlyOwner` call (deliberate or mistaken) permanently locks 100% of the LP funds deposited for that token, with no recovery path — total, irreversible loss of funds for every LP holding that token's `AssetToken`.

**Proof of Concept:**
Add the following test to `ThunderLoanTest.t.sol` (uses the existing `setAllowedToken`/`hasDeposits` modifiers):

```diff
+    function testDisablingTokenStrandsLPFunds() public setAllowedToken hasDeposits {
+        AssetToken oldAsset = thunderLoan.getAssetFromToken(tokenA);
+        assertEq(tokenA.balanceOf(address(oldAsset)), DEPOSIT_AMOUNT);
+
+        vm.prank(thunderLoan.owner());
+        thunderLoan.setAllowedToken(tokenA, false);
+
+        // liquidityProvider can no longer redeem the funds sitting in `oldAsset`
+        vm.prank(liquidityProvider);
+        vm.expectRevert(abi.encodeWithSelector(ThunderLoan.ThunderLoan__NotAllowedToken.selector, address(tokenA)));
+        thunderLoan.redeem(tokenA, type(uint256).max);
+
+        // re-enabling the token does not restore access: a new, empty AssetToken is deployed
+        vm.prank(thunderLoan.owner());
+        thunderLoan.setAllowedToken(tokenA, true);
+        assertTrue(address(thunderLoan.getAssetFromToken(tokenA)) != address(oldAsset));
+
+        // oldAsset still legitimately holds the LP's funds; ThunderLoan can never reach them again
+        assertEq(tokenA.balanceOf(address(oldAsset)), DEPOSIT_AMOUNT);
+    }
```

**Recommended Mitigation:**
1. Do not `delete` the mapping entry on disable. Track an allow-listed/paused status separately (e.g. a `bool`/enum per token) so `revertIfNotAllowedToken` can block *new* deposits/flash loans while `redeem()` still resolves to the same, still-referenced `AssetToken`.
2. If a token must truly be retired, add an explicit migration/sweep path that lets LPs (or the owner, transparently) withdraw the old `AssetToken`'s remaining underlying pro-rata before the mapping is ever cleared.

---

# Medium

## [M-1] `OracleUpgradeable::getPriceInWeth` relies on TSwap's manipulable spot price, allowing flash-loan fee manipulation

**Severity:** Medium

**Description:**
`getCalculatedFee()` — used both to price flash loans and, per [H-2], to inflate the exchange rate on deposit — derives the token's value from `OracleUpgradeable.sol::getPriceInWeth`, which calls `ITSwapPool::getPriceOfOnePoolTokenInWeth()`. On the real TSwap AMM this is the pool's live spot price, computed directly from its reserves, with no time-weighted averaging. Spot prices on a constant-product AMM can be pushed arbitrarily far within a single transaction by a sufficiently large swap, and pushed back afterward — and since flash loans exist to provide large, uncollateralized, same-transaction capital, an attacker does not need their own capital to do this.

**Impact:**
An attacker can, in one transaction: (1) acquire a large amount of the target token (e.g. via a flash loan from TSwap itself), (2) swap it into the TSwap pool to push `getPriceOfOnePoolTokenInWeth()` down, (3) call `ThunderLoan::flashloan` while the price is depressed so `getCalculatedFee` returns a near-zero fee, (4) repay the (nearly free) flash loan, then (5) swap back to restore the TSwap price — all atomically. This lets an attacker systematically avoid paying flash-loan fees, directly reducing LP yield, and (combined with H-2) can also be used to manipulate the size of the exchange-rate bump applied elsewhere.

**Proof of Concept:**
The test suite's `MockTSwapPool.getPriceOfOnePoolTokenInWeth()` (test/mocks/MockTSwapPool.sol) always returns a constant `1e18` and doesn't model reserves, so this must be exercised against a real/realistic TSwap pool (e.g. a fork test, or a mock upgraded to track reserves):
1. Deploy/point at a TSwap pool for `tokenA`/WETH seeded with realistic reserves.
2. From an attacker contract, acquire a large amount of `tokenA` (e.g. flash-loaned from TSwap) and swap it into the pool, sharply moving `getPriceOfOnePoolTokenInWeth()` down.
3. In the same transaction, call `ThunderLoan::flashloan(attacker, tokenA, amount, "")` — `getCalculatedFee` now computes a much smaller fee because `getPriceInWeth(tokenA)` is depressed.
4. Repay the `ThunderLoan` flash loan cheaply, then swap back in TSwap to restore the price and repay the TSwap flash loan.

**Recommended Mitigation:**
- Do not price flash-loan fees off a single AMM's instantaneous spot price. Use a manipulation-resistant oracle: a TWAP over multiple blocks, a Chainlink price feed, or a multi-source aggregation.
- If TSwap must remain the source, sanity-check the spot price against a longer-window TWAP and revert or clamp when they diverge beyond a configured threshold.

---

## [M-2] Centralization risk — a single owner key can arbitrarily change the flash-loan fee and upgrade the entire protocol with no delay or cap

**Severity:** Medium

**Description:**
`ThunderLoan::updateFlashLoanFee` lets `onlyOwner` set `s_flashLoanFee` to anything up to `s_feePrecision` (i.e. up to 100%) instantly, with no timelock and no notice to active users. Separately, `_authorizeUpgrade` gates UUPS upgrades with only `onlyOwner`, so the same key can swap out the entire implementation at any time (as demonstrated by the storage-collision scenario in [H-1]).

**Impact:**
A single compromised, malicious, or simply mistaken owner key can (1) front-run/grief a pending flash loan by spiking the fee toward 100% right before it executes, or (2) push an arbitrary new implementation via `upgradeTo` with no window for LPs to react or exit beforehand.

**Recommended Mitigation:**
- Route owner-only actions (fee changes and upgrades) through a timelock or multisig with a mandatory delay, giving users a window to withdraw before a change takes effect.
- Cap `updateFlashLoanFee` to a sane maximum well below 100%, rather than `s_feePrecision`.

---

# Low

## [L-1] `ThunderLoan::flashloan` has no reentrancy guard and no restriction on which tokens can be listed

**Severity:** Low

**Description:**
`flashloan()` hands control to an arbitrary `receiverAddress` via `functionCall` mid-execution. Neither it nor `deposit()`/`redeem()` carry a `nonReentrant` guard — no `ReentrancyGuard` is even imported. The final balance check in `flashloan()` (`endingBalance < startingBalance + fee`) happens to still hold under naive reentrancy today, but that's incidental rather than by design: there's no defense-in-depth if a future change, or an unusual listed `token` (e.g. one with transfer hooks/callbacks such as ERC-777, or a fee-on-transfer token), introduces a path where reentering `deposit`, `redeem`, or `flashloan` mid-call reads `s_currentlyFlashLoaning`, `totalSupply()`, or `s_exchangeRate` inconsistently. `setAllowedToken` has no restriction preventing the owner from listing such non-standard tokens.

**Impact:**
Low today — no concrete exploit was found against the current logic — but it's a fragile foundation: any future refactor of `deposit`/`redeem`/`flashloan`, or the listing of a single non-standard/malicious ERC20, could turn this into an exploitable reentrancy.

**Recommended Mitigation:**
- Add OpenZeppelin's `ReentrancyGuardUpgradeable` and mark `deposit`, `redeem`, and `flashloan` as `nonReentrant`.
- Document (or enforce on-chain) that only standard, non-rebasing, non-fee-on-transfer ERC20 tokens without transfer callbacks may be passed to `setAllowedToken`.

---

## [L-2] `ThunderLoan::repay` does not itself account for the fee, relying entirely on `flashloan`'s balance check

**Severity:** Low

**Description:**
`repay(token, amount)` transfers exactly `amount` from the caller to the `AssetToken`, with no reference to the fee computed for the active flash loan, and performs no check that `amount` actually covers `amount_borrowed + fee`. This isn't independently exploitable, because `flashloan()` re-derives the real invariant itself after the callback returns, by comparing the `AssetToken`'s actual balance (`endingBalance`) against `startingBalance + fee` — regardless of whether `repay()` was called at all, or with what argument. `repay()` is effectively a convenience transfer helper for borrowers, not an accounting/security boundary.

**Impact:**
No direct fund-loss vector today, since `flashloan()`'s own post-callback check reverts on under-repayment either way. However, as a public function that gives the impression of doing accounting it doesn't, it's a footgun for future integrators (e.g. anyone coding against `IThunderLoan::repay`) who might assume it verifies sufficiency on its own.

**Recommended Mitigation:**
Either have `repay()` compute and require `amount == expectedAmount + fee` explicitly (tracking the active loan's expected repayment in storage, keyed by token), or clearly document it as a non-validating transfer helper so integrators don't rely on it for correctness.

---

# Informational

## [I-1] `Deposit` event emitted before state is finalized

**Severity:** Informational

**Description:**
In `deposit()`, `emit Deposit()` fires before `assetToken.mint()` and `assetToken.updateExchangeRate()` are called, breaking the checks-effects-interactions-then-log convention used elsewhere in the codebase.

**Impact:**
Cosmetic/consistency only — a revert later in the same call still reverts the emitted log, so no incorrect log can ever be observed on-chain.

**Recommended Mitigation:**
Move `emit Deposit()` to the end of the function, after all state changes, for consistency.

---

## [I-2] `IThunderLoan` interface is dead code and can drift from the implementation

**Severity:** Informational

**Description:**
`src/interfaces/IThunderLoan.sol` declares `repay(address token, uint256 amount)`, but `ThunderLoan` never declares `is IThunderLoan`, and no contract in scope references this interface.

**Impact:**
Dead code; also a latent trap, since its `repay(address, uint256)` signature could silently drift from `ThunderLoan.sol::repay(IERC20, uint256)` without the compiler ever catching a mismatch.

**Recommended Mitigation:**
Either have `ThunderLoan` formally implement `IThunderLoan`, or remove the unused interface.

---

# Gas

## [G-1] `ThunderLoan::s_feePrecision` could be declared `constant`

**Severity:** Gas

**Description:**
`s_feePrecision` (ThunderLoan.sol) is set once in `initialize()` to `1e18` and never changed afterward, yet it's stored as a regular storage variable and read (SLOAD) on every `getCalculatedFee` call. `ThunderLoanUpgraded` already fixes this by declaring `FEE_PRECISION` as a `constant` — though note this specific change is also the root cause of the storage collision in [H-1], so it must be paired with a placeholder slot if applied to an in-place upgrade.

**Impact:**
Minor extra gas cost on every fee calculation; no functional risk.

**Recommended Mitigation:**
Declare the value as `constant` in any implementation that is deployed fresh (not upgraded in-place without preserving storage layout).

---

*End of report.*
