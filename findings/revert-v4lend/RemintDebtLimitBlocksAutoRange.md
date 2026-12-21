# Remint re-checks debt limit on unchanged debt, so AUTO_RANGE silently fails but stays active: LP fees lost, protocol fee charged

## Summary
When `V4Vault.transform` replaces a loan's collateral NFT with a reminted one, the vault moves the loan's debt shares from the old token id to the new one. The token's `totalDebtShares` ends where it started, so no debt is added. The vault still books the move as removal and re-addition, and the re-addition runs `_checkTokenDebtLimit` on the token's full existing debt, as if it were a new borrow. A token's debt can legitimately sit above its limit. Once borrowers have used a token's `tokenDebtLimits` budget in full, interest accrual pushes the debt past it without any new borrowing. A lender withdrawal can likewise shrink the supply-relative cap below the existing debt. This is by design: the team documents the limit as an admission bound, where new borrowing is checked while interest accrual, repayments and lender withdrawals remain live. In that state every remint of a vault position holding the token reverts with `CollateralValueLimit`. RevertHook's AUTO_RANGE goes through such a remint, so it fails for every affected vault position. The hook swallows the failure: the swap that fired the trigger succeeds, and the only trace is a `HookActionFailed` event. The fired trigger is already consumed, so the automation is dead from then on. Because the whole vault transform is rolled back, the position is also never deactivated. Its config still shows AUTO_RANGE and its activation clock keeps running, so the position owner has no on-chain sign that the automation has stopped. The position stays out of range and earns no LP fees, while the hook keeps charging the protocol fee on its fees as if the automation were still running.

## Finding Description
For a vault position, RevertHook runs AUTO_RANGE as a vault transform: `_handleAutoRange` removes the position's triggers and calls `_executePositionAction`, which for a vault owner goes to `_transformViaVault`. The sidecar removes the liquidity, swaps, and mints the new position to the vault, then calls `vault.notifyERC721Received` outside any try block, so a revert in the vault's bookkeeping aborts the whole transform. `_transformViaVault` catches that failure and returns `false`:

`RevertHookExecution.sol::_handleAutoRange` L136-L148: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/hook/RevertHookExecution.sol?lines=136,148
```solidity
// @custom:accepted-risk AUDIT-ACCEPTED-HOOK-TRIGGER-CONSUME
// Triggers are consumed before action execution. Failed actions emit recovery
// events rather than automatically re-arming the fired trigger.
_removePositionTriggersWithConfig(tokenId, poolKey, _positionConfigs[tokenId]);

if (!_executePositionAction(
        owner,
        tokenId,
        abi.encodeCall(this.autoRange, (poolKey, tokenId)),
        abi.encodeCall(positionActions.autoRange, (poolKey, tokenId))
    )) {
    _emitActionFailed(tokenId, Mode.AUTO_RANGE);
}
```

`RevertHookExecution.sol::_transformViaVault` L271-L277: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/hook/RevertHookExecution.sol?lines=271,277
```solidity
function _transformViaVault(address vault, uint256 tokenId, bytes memory data) internal returns (bool success) {
    _setHookTransformToken(tokenId);
    try IVault(vault).transform(tokenId, address(this), data) {
        success = true;
    } catch {}
    _setHookTransformToken(0);
}
```

`RevertHookActionBase.sol::_mintPosition` L382-L384: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/hook/RevertHookActionBase.sol?lines=382,384
```solidity
if (_vaults[recipient]) {
    IVault(recipient).notifyERC721Received(newTokenId, recipient);
}
```

When the vault receives the new NFT in transform mode, `_handleErc721Received` moves the debt. It copies the old loan's debt shares to the new token id, removes the old loan through `_cleanupLoan`, and then adds the same shares for the new token id through `_updateAndCheckCollateral` with `oldShares = 0`:

`V4Vault.sol::_handleErc721Received` L574-L587: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/vault/V4Vault.sol?lines=574,587
```solidity
uint256 debtShares = loans[oldTokenId].debtShares;

// copy debt to new token
loans[tokenId] = Loan(debtShares);

_checkHookAllowed(tokenId);
_addTokenToOwner(owner_, tokenId);
emit Add(tokenId, owner_, oldTokenId);

// remove debt from old loan
_cleanupLoan(oldTokenId, debtExchangeRateX96, lendExchangeRateX96);

// sets data of new loan
_updateAndCheckCollateral(tokenId, debtExchangeRateX96, lendExchangeRateX96, 0, debtShares);
```

`V4Vault.sol::_cleanupLoan` L1431-L1434:
```solidity
function _cleanupLoan(uint256 tokenId, uint256 debtExchangeRateX96, uint256 lendExchangeRateX96) internal {
    _updateAndCheckCollateral(tokenId, debtExchangeRateX96, lendExchangeRateX96, loans[tokenId].debtShares, 0);
    delete loans[tokenId];
}
```

The removal takes the decrease branch, which only subtracts. The re-addition takes the increase branch, which adds the shares back and then checks both tokens of the position against their limits:

`V4Vault.sol::_updateAndCheckCollateral` L1599-L1611: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/vault/V4Vault.sol?lines=1599,1611
```solidity
if (oldShares > newShares) {
    uint192 difference = _toUint192(oldShares - newShares);
    tokenConfigs[token0].totalDebtShares -= difference;
    tokenConfigs[token1].totalDebtShares -= difference;
} else {
    uint192 difference = _toUint192(newShares - oldShares);
    tokenConfigs[token0].totalDebtShares += difference;
    tokenConfigs[token1].totalDebtShares += difference;

    uint256 lentAssets = _settledLentAssets(lendExchangeRateX96);
    _checkTokenDebtLimit(token0, debtExchangeRateX96, lentAssets);
    _checkTokenDebtLimit(token1, debtExchangeRateX96, lentAssets);
}
```

`_checkTokenDebtLimit` does not compare the change. It converts the token's whole debt shares, after the shares are added back, into vault asset units at the current debt exchange rate, and compares that amount with the absolute budget and with the supply-relative cap, both also in asset units:

`V4Vault.sol::_checkTokenDebtLimit` L1615-L1626: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/vault/V4Vault.sol?lines=1615,1626
```solidity
function _checkTokenDebtLimit(address token, uint256 rate, uint256 lentAssets) internal view {
    TokenConfig storage config = tokenConfigs[token];
    uint256 debt = _convertToAssets(config.totalDebtShares, rate, Math.Rounding.Ceil);
    uint256 factor = config.collateralValueLimitFactorX32;
    uint256 budget = tokenDebtLimits[token];
    if (budget == 0) {
        budget = factor == type(uint32).max ? globalDebtLimit : globalDebtLimit.mulDiv(factor, Q32);
    }
    if (debt > budget || (factor < type(uint32).max && debt > lentAssets.mulDiv(factor, Q32))) {
        revert CollateralValueLimit();
    }
}
```

The token's debt can exceed its limit without any new borrowing, in two ways. The first is interest. `debt` is the token's debt shares converted at the current debt exchange rate, so it grows every second, while the absolute `tokenDebtLimits` budget stays fixed. Suppose the vault owner sets a budget for a token, and borrowers then borrow against positions holding that token until the budget is used in full. Every one of those borrows passes the check, because the check is `debt > budget` and the debt never goes past the budget. The limit is never changed after that. Interest then accrues, and the token's debt rises above the budget without anyone borrowing. The second is a lender withdrawal: `_settledLentAssets` is the current lender supply, and `_withdraw` lowers it straight away ("supply that was already settled shrinks the bounds at once"), which lowers the `lentAssets × factor` cap under the existing debt. Neither path checks the limit, which is intended. Once the token is in this state, the next remint of any vault position holding it adds back exactly the shares it just removed and still reverts with `CollateralValueLimit`. `notifyERC721Received` reverts, the whole `vault.transform` reverts, and `_transformViaVault` returns `false`.

The hook handles this failure silently. `_transformViaVault` swallows the revert, so the swap that fired the trigger goes through normally and `_handleAutoRange` only emits `HookActionFailed`. The triggers were removed before the action ran, so nothing will fire AUTO_RANGE for this position again. The position is not switched off either. `autoRange` does have a branch for a failed remint that restores the old liquidity and deactivates the position, but it only runs when the mint itself fails. Here the mint succeeds and the revert comes afterwards from the vault, which rolls back the whole `vault.transform`, so that branch is never reached. The position keeps `MODE_AUTO_RANGE` in its config and a non-zero `lastActivated`, so to the position owner and to the hook's fee logic it looks exactly like a position whose automation is still running.

This is not V4LE-87 again. In the same review round, V4LE-77 led the team to add the absolute per-token budget, and V4LE-87 reported that a token's debt can drift above its cap as interest accrues. The team fixed the first and accepted the second, and described the resulting limit as an admission bound: new borrowing is checked, while interest accrual, repayments and lender withdrawals remain live (`audit-followup-fixes.md`, V4LE-77; `audit-deferred-findings.md`, V4LE-87). This report does not dispute that the over-limit state is allowed. The bug is that `_handleErc721Received` treats a remint as an admission when it is not one: the remint only moves debt the loan already has to a new token id and adds no debt. Combined with the accepted drift, the admission check in the remint path turns an accepted state into a block on every remint of the token.

## Impact Explanation
Medium. Once a token is over its limit, AUTO_RANGE stops working for every vault position that holds the token, not only for the loan that pushed it over. No attacker is needed, and the state lasts until borrowers repay, lenders deposit, or the vault owner raises the limit.

The position owner loses LP fees. When the price leaves the range, AUTO_RANGE fails and the fired trigger is already consumed, so it never runs again. The position stays in its old range and earns no swap fees while the price is out, where a reminted position in a new range around the price would have kept earning them. The position owner cannot fix it by hand either: a range change through an allowlisted transformer (`V4Utils`, `LeverageTransformer`) also mints a new NFT to the vault and reverts in the same check. Even after the token is back under its limit, the position has no triggers left. Adding liquidity does not bring them back either: `afterAddLiquidity` re-arms the triggers only for a position that is deactivated, and this position still counts as activated. Its automation stays dead until the position owner calls `setPositionConfig` again, which a silent failure gives them no reason to do.

The position owner also keeps paying the protocol fee. The failure is silent and the position still shows AUTO_RANGE as active, so the hook keeps counting it as activated. When the position's fees are next collected, the full `lpFeeBps` protocol fee is charged, as if the position had been automated for the whole time since the last collection, including the time after the failure when it had no triggers.

## Likelihood Explanation
High. Either of the two conditions in `_checkTokenDebtLimit` is enough to block every remint of the token, and each is reached through normal use. No attacker is needed: time passing alone accrues the interest that crosses the budget, and a single large lender withdrawal, such as a whale exiting, lowers the supply-relative cap below the existing debt at once.

- Interest breaks `debt > budget`: the team's deployment checklist tells owners to set explicit `tokenDebtLimits` budgets, and the vault always charges interest. A budget exists to be binding, so borrowers fill it whenever demand for the token is high. Once the budget is used in full, interest alone pushes `debt` over `budget` within the next second, with no further action from anyone.
- Withdrawal breaks `debt > lentAssets × factor`: on a token with a supply-relative cap (`collateralValueLimitFactorX32 < type(uint32).max`) the debt does not even need to be near the cap: a large lender withdrawal of settled supply lowers `lentAssets` at once and can put the cap below the existing debt in one step, and when the debt is already near the cap, any withdrawal, however small, does the same. Lender withdrawals are a normal operation that the vault deliberately does not restrict.

## Proof of Concept
The two tests show that a remint which adds no debt is still rejected by the token debt limit, once after interest carries the debt over the budget and once after a lender withdrawal lowers the supply-relative cap, and that in both cases AUTO_RANGE fails silently while the hook still treats the positions as automated. The withdrawal test also shows that the hook keeps charging the full protocol fee, counting the time after the failure as automated time.

Create a new file `test/POC_RemintDebtLimitBlocksAutoRange.t.sol` and paste the code below into it:

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.30;

import {Vm} from "forge-std/Vm.sol";
import {console} from "forge-std/console.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {IERC721} from "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import {Currency} from "@uniswap/v4-core/src/types/Currency.sol";
import {StateLibrary} from "@uniswap/v4-core/src/libraries/StateLibrary.sol";
import {Constants} from "@uniswap/v4-core/test/utils/Constants.sol";
import {IWETH9} from "@uniswap/v4-periphery/src/interfaces/external/IWETH9.sol";

import {RevertHookState} from "src/hook/RevertHookState.sol";
import {PositionModeFlags} from "src/hook/lib/PositionModeFlags.sol";
import {IVault} from "src/vault/interfaces/IVault.sol";
import {V4Vault} from "src/vault/V4Vault.sol";
import {InterestRateModel} from "src/vault/InterestRateModel.sol";

import {RevertHookTest} from "./hook/RevertHook.t.sol";

contract POC_RemintDebtLimitBlocksAutoRange is RevertHookTest {
    uint256 constant LENT = 1 ether;
    uint256 constant LOAN_DEBT = 0.25 ether; // per position, two positions fill the budget
    uint256 constant PARTIAL_LOAN_DEBT = 0.175 ether; // per position, two positions use 70% of the 50% cap
    uint32 constant HALF_X32 = uint32(2 ** 31); // 50% concentration factor
    uint256 constant WHALE_WITHDRAW = LENT / 2; // a lender withdraws half the supply

    // pool, currency0/currency1 and positions come from RevertHookTest.setUp; borrow asset is currency0
    V4Vault vault;

    // nothing changes except one large lender withdrawal, and every AUTO_RANGE of that token fails
    function test_lenderWithdrawal_blocksAllAutoRanges() public {
        // zero interest so only the withdrawal changes the cap; currency0 debt capped at 50% of supply
        _deployVault(new InterestRateModel(0, 0, 0, 0), HALF_X32);

        // both loans together use only 70% of the cap
        _createLoanWithAutoRange(token2Id, PARTIAL_LOAN_DEBT);
        _createLoanWithAutoRange(token3Id, PARTIAL_LOAN_DEBT);
        (,, uint192 debtSharesBefore) = vault.tokenConfigs(Currency.unwrap(currency0));
        uint256 snapshot = vm.snapshotState();

        // ---------- state "no withdrawal": the price moves, both positions are reminted ----------

        // price leaves both ranges, both AUTO_RANGE remints succeed
        Vm.Log[] memory logs = _triggerAutoRange();
        assertFalse(_sawHookActionFailed(logs, token2Id, RevertHookState.Mode.AUTO_RANGE), "token2 remint ok");
        assertFalse(_sawHookActionFailed(logs, token3Id, RevertHookState.Mode.AUTO_RANGE), "token3 remint ok");
        assertEq(positionManager.getPositionLiquidity(token2Id), 0, "token2 moved to a new range");
        assertEq(positionManager.getPositionLiquidity(token3Id), 0, "token3 moved to a new range");
        uint256 replacementId = positionManager.nextTokenId() - 1;
        assertGt(positionManager.getPositionLiquidity(replacementId), 0, "replacement holds the liquidity");

        // the remint adds no debt: token debt shares unchanged
        (,, uint192 debtSharesReminted) = vault.tokenConfigs(Currency.unwrap(currency0));
        assertEq(debtSharesReminted, debtSharesBefore, "token debtShares unchanged after remint");

        // ---------- state "withdrawal": same start, a lender withdraws half the supply before the same price move ----------

        // withdraw half the supply, which halves the cap below the existing debt
        vm.revertToState(snapshot);
        vault.withdraw(WHALE_WITHDRAW, address(this), address(this));

        // the same price move, both AUTO_RANGE remints now revert on the concentration cap
        uint256 nextTokenIdBefore = positionManager.nextTokenId();
        logs = _triggerAutoRange();
        _assertAutoRangeFailed(logs, token2Id, PARTIAL_LOAN_DEBT);
        _assertAutoRangeFailed(logs, token3Id, PARTIAL_LOAN_DEBT);
        assertEq(positionManager.nextTokenId(), nextTokenIdBefore, "no replacement minted");
        (uint32 lowerSize, uint32 upperSize) = _getTriggerListSizes();
        assertEq(lowerSize + upperSize, 0, "all triggers consumed");

        // the remint would not have added any debt: token debt shares and debt in asset unchanged
        (,, uint192 debtSharesAfter) = vault.tokenConfigs(Currency.unwrap(currency0));
        assertEq(debtSharesAfter, debtSharesBefore, "token debtShares unchanged");
        assertEq(_debtInAsset(token2Id) + _debtInAsset(token3Id), 2 * PARTIAL_LOAN_DEBT, "no new debt");

        // the hook still treats both positions as automated: config kept, active-time clock running
        _assertStillActivated(token2Id);
        _assertStillActivated(token3Id);

        // a day later the price comes back into the old range and the position earns LP fees again
        vm.warp(vm.getBlockTimestamp() + 1 days);
        _moveTickUpUntil(tickLower3, 1e16, 50);
        (, int24 tick,,) = StateLibrary.getSlot0(poolManager, poolId);
        assertTrue(tick >= tickLower3 && tick < tickUpper3, "price back in old range");
        _swapHookedPoolBothWays(5e15);

        // automation was dead for the whole period, yet the full protocol fee is taken
        (uint256 lpFee, uint256 charged) = _collectFees(token3Id);
        console.log("LP fees collected since the last collection", lpFee);
        console.log("protocol fee charged", charged);
        console.log("full-rate fee at lpFeeBps", lpFee * feeController.lpFeeBps() / 10000);
        console.log("lpFeeBps", feeController.lpFeeBps());
        assertGt(charged, 0, "charged with automation dead for the whole period");
        assertApproxEqAbs(charged, lpFee * feeController.lpFeeBps() / 10000, 2, "charged for 100% active time");
    }

    // interest alone carries the token debt over its budget, and every AUTO_RANGE of that token fails
    function test_interestAccrual_blocksAllAutoRanges() public {
        // vault with interest, no supply-relative cap on currency0
        _deployVault(new InterestRateModel(0, Q64_TEST * 5 / 100, Q64_TEST * 109 / 100, Q64_TEST * 80 / 100), type(uint32).max);

        // the owner sets the currency0 budget, then both loans borrow it in full
        vault.setTokenDebtLimit(Currency.unwrap(currency0), 2 * LOAN_DEBT);
        _createLoanWithAutoRange(token2Id, LOAN_DEBT);
        _createLoanWithAutoRange(token3Id, LOAN_DEBT);
        (,, uint192 debtSharesBefore) = vault.tokenConfigs(Currency.unwrap(currency0));

        // a day passes, interest accrues
        vm.warp(vm.getBlockTimestamp() + 1 days);

        // someone swaps the price out of both ranges, both AUTO_RANGE remints revert on the budget
        uint256 nextTokenIdBefore = positionManager.nextTokenId();
        Vm.Log[] memory logs = _triggerAutoRange();
        _assertAutoRangeFailed(logs, token2Id, LOAN_DEBT);
        _assertAutoRangeFailed(logs, token3Id, LOAN_DEBT);
        assertEq(positionManager.nextTokenId(), nextTokenIdBefore, "no replacement minted");
        (uint32 lowerSize, uint32 upperSize) = _getTriggerListSizes();
        assertEq(lowerSize + upperSize, 0, "all triggers consumed");

        // the remint would not have added any debt: token debt shares unchanged, only interest moved the debt
        (,, uint192 debtSharesAfter) = vault.tokenConfigs(Currency.unwrap(currency0));
        assertEq(debtSharesAfter, debtSharesBefore, "token debtShares unchanged");
        assertGt(_debtInAsset(token2Id) + _debtInAsset(token3Id), 2 * LOAN_DEBT, "interest pushed debt over budget");

        // the hook still treats both positions as automated
        _assertStillActivated(token2Id);
        _assertStillActivated(token3Id);
    }

    ////// helper function //////

    // vault lending currency0 (asset), currency0/currency1 collateral at 90%, the hook allowlisted, LENT supplied
    function _deployVault(InterestRateModel irm, uint32 limitFactor0X32) internal {
        vault = new V4Vault(
            "Test Lending Vault", "TLV", Currency.unwrap(currency0), positionManager, irm, v4Oracle, IWETH9(address(0))
        );
        uint32 collateralFactor = uint32((uint256(1) << 32) * 9 / 10);
        vault.setTokenConfig(Currency.unwrap(currency0), collateralFactor, limitFactor0X32);
        vault.setTokenConfig(Currency.unwrap(currency1), collateralFactor, type(uint32).max);
        vault.setLimits(0, 100 ether, 100 ether, 100 ether, 100 ether);
        vault.setHookAllowList(address(hook), true);
        vault.setTransformer(address(hook), true);
        hook.setVault(address(vault));

        // keep the loans healthy so only the debt limit can block the remint
        v4Oracle.setMockPositionValue(100 ether);

        IERC20(Currency.unwrap(currency0)).approve(address(vault), LENT);
        vault.deposit(LENT, address(this));
    }

    // deposit the position, borrow debt and enable AUTO_RANGE through the hook
    function _createLoanWithAutoRange(uint256 id, uint256 debt) internal {
        IERC721(address(positionManager)).approve(address(vault), id);
        vault.create(id, address(this));
        vault.approveTransform(id, address(hook), true);
        vault.borrow(id, debt);
        hook.setPositionConfig(
            id, _buildNonVaultModeConfig(PositionModeFlags.MODE_AUTO_RANGE, true, false, type(int24).min, type(int24).max)
        );
    }

    // swap the price below both positions' range and return the logs
    function _triggerAutoRange() internal returns (Vm.Log[] memory) {
        vm.recordLogs();
        swapRouter.swapExactTokensForTokens({
            amountIn: 7e17,
            amountOutMin: 0,
            zeroForOne: true,
            poolKey: poolKey,
            hookData: Constants.ZERO_BYTES,
            receiver: address(this),
            deadline: block.timestamp
        });
        return vm.getRecordedLogs();
    }

    // AUTO_RANGE failed: event emitted, old position untouched and still collateral in the vault
    function _assertAutoRangeFailed(Vm.Log[] memory logs, uint256 id, uint256 debt) internal view {
        assertTrue(_sawHookActionFailed(logs, id, RevertHookState.Mode.AUTO_RANGE), "AUTO_RANGE failed");
        assertGt(positionManager.getPositionLiquidity(id), 0, "old position keeps its liquidity");
        assertEq(vault.ownerOf(id), address(this), "old position still in the vault");
        assertEq(vault.loans(id), debt, "loan debt shares unchanged");
    }

    // the hook still has AUTO_RANGE configured and the active-time clock running
    function _assertStillActivated(uint256 id) internal view {
        (uint8 modeFlags,,,,,,,,,,,,) = hook.positionConfigs(id);
        assertEq(modeFlags, PositionModeFlags.MODE_AUTO_RANGE, "AUTO_RANGE still configured");
        (,, uint32 lastActivated,,,,,) = hook.positionStates(id);
        assertGt(lastActivated, 0, "still activated");
    }

    // collect only the accrued LP fees of a vault position, return the fees and the protocol fee taken
    function _collectFees(uint256 id) internal returns (uint256 lpFee, uint256 charged) {
        vm.recordLogs();
        (uint256 received0, uint256 received1) = vault.decreaseLiquidityAndCollect(
            IVault.DecreaseLiquidityAndCollectParams({
                tokenId: id,
                liquidity: 0,
                amount0Min: 0,
                amount1Min: 0,
                feeAmount0: type(uint128).max,
                feeAmount1: type(uint128).max,
                deadline: block.timestamp,
                recipient: address(this),
                decreaseLiquidityHookData: ""
            })
        );
        SendProtocolFeeEvent memory protocolFee = _findSendProtocolFee(vm.getRecordedLogs(), id);
        assertTrue(protocolFee.found, "protocol fee charged");
        charged = protocolFee.amount0 + protocolFee.amount1;
        lpFee = received0 + received1 + charged;
    }

    function _debtInAsset(uint256 id) internal view returns (uint256 debtInAsset) {
        (debtInAsset,,,,) = vault.loanInfo(id);
    }
}
```

Result:

```
Ran 2 tests for test/POC_RemintDebtLimitBlocksAutoRange.t.sol:POC_RemintDebtLimitBlocksAutoRange
[PASS] test_interestAccrual_blocksAllAutoRanges() (gas: 9661078)
Logs:
  tickStart 0
  tokenId liquidity 100000000000000000000

[PASS] test_lenderWithdrawal_blocksAllAutoRanges() (gas: 13019747)
Logs:
  tickStart 0
  tokenId liquidity 100000000000000000000
  LP fees collected since the last collection 91805717607089
  protocol fee charged 1836114352141
  full-rate fee at lpFeeBps 1836114352141
  lpFeeBps 200

Suite result: ok. 2 passed; 0 failed; 0 skipped; finished in 29.68ms (25.83ms CPU time)

Ran 1 test suite in 50.98ms (29.68ms CPU time): 2 tests passed, 0 failed, 0 skipped (2 total tests)
```

The hook charges the protocol fee on all LP fees collected since the last collection, scaled by the share of that time the position counted as activated. The failed AUTO_RANGE left the position activated, so the whole day after the failure counts as automated time and the share is full: `protocol fee charged` equals `full-rate fee at lpFeeBps`. Had the failure deactivated the position, only the short time before the failure would count, and almost no protocol fee would be taken.

## Recommendation
Do not run the admission check when a remint only moves a loan's existing debt to a new position over the same two tokens. Read the old position's tokens before `_cleanupLoan`. If the new position holds the same tokens, add the shares back without calling `_checkTokenDebtLimit`. Keep the check when the new position holds different tokens, because then the debt really does become new exposure for those tokens.

`V4Vault.sol::_handleErc721Received` L583-L587:

```diff
+               (Currency oldCurrency0, Currency oldCurrency1) = _getPositionTokens(oldTokenId);
+
                // remove debt from old loan
                _cleanupLoan(oldTokenId, debtExchangeRateX96, lendExchangeRateX96);

-               // sets data of new loan
-               _updateAndCheckCollateral(tokenId, debtExchangeRateX96, lendExchangeRateX96, 0, debtShares);
+               (Currency newCurrency0, Currency newCurrency1) = _getPositionTokens(tokenId);
+               if (oldCurrency0 == newCurrency0 && oldCurrency1 == newCurrency1) {
+                   // same tokens: existing debt moves to the new token id, nothing is admitted
+                   uint192 shares = _toUint192(debtShares);
+                   tokenConfigs[Currency.unwrap(newCurrency0)].totalDebtShares += shares;
+                   tokenConfigs[Currency.unwrap(newCurrency1)].totalDebtShares += shares;
+               } else {
+                   // sets data of new loan
+                   _updateAndCheckCollateral(tokenId, debtExchangeRateX96, lendExchangeRateX96, 0, debtShares);
+               }
```
