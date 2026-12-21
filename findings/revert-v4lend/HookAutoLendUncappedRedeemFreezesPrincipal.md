# Hook AUTO_LEND exits redeem all shares without a `maxRedeem` cap, freezing lent principal when the lend vault is short of cash

## Summary
RevertHook's AUTO_LEND deposits an out-of-range position's single-sided tokens into an ERC4626 lend vault and holds the shares for the owner. Both ways out, the owner's `autoLendForceExit` and the automatic `autoLendWithdraw`, redeem all recorded shares in one call, without checking how many the vault currently allows (`maxRedeem`). The deployed hook lends into the protocol's own `V4Vault`, whose `maxRedeem` is bounded by the cash the vault holds, and that cash is regularly smaller than a single lent position when utilization sits near the interest rate kink. In that state `autoLendForceExit` reverts with `InsufficientLiquidity`, the automatic withdraw fails silently, and the shares stay locked in the hook. The owner can take neither the cash that is available nor the shares themselves, and gets nothing back until the vault's free cash exceeds the whole position. The standalone `AutoLend` automator had the same flaw, reported as V4LE-96 and fixed by capping each redemption at `maxRedeem` and handing the shares that cannot be redeemed to the owner, so an `AutoLend` user in the same vault state leaves at once with the available cash plus the remaining shares. That fix was never applied to the hook.

## Finding Description
The protocol has two implementations of the same AUTO_LEND strategy. The standalone automator `AutoLend` is driven by an operator, and RevertHook runs the same strategy from `afterSwap` through its `RevertHookAutoLendActions` sidecar. In both, an out-of-range position is removed and its single-sided token amount is deposited into an ERC4626 lend vault. The resulting vault shares are held in custody by the automator or the hook. When the price comes back toward the range, the shares are redeemed and the proceeds are re-added as liquidity. The owner can also leave at any time through `forceExit` / `autoLendForceExit`. For the hook, the lend vault is set per token by the hook owner with `setAutoLendVault`. The deployment scripts register the protocol's own `V4Vault` as the USDC lend vault, so the hook is an ordinary lender in the lending pool.

The previous review reported V4LE-96 (Medium) against the automator. A compliant ERC4626 vault may let a holder redeem fewer shares than it owns (`maxRedeem` below the balance). Asking it to redeem everything then reverts, and the lent principal is stranded. The team fixed this in `AutoLend` only. `withdraw` now redeems `min(recorded shares, maxRedeem)` and keeps the rest in custody for a later call. `forceExit` redeems what the vault permits and transfers the remaining vault shares to the NFT owner, so the owner always leaves with either assets or the shares themselves:

`AutoLend.sol::_redeemableShares` L424-L427: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/automators/AutoLend.sol?lines=424,427
```solidity
function _redeemableShares(LendState memory state) internal view returns (uint256) {
    uint256 maxRedeem = IERC4626(state.vault).maxRedeem(address(this));
    return maxRedeem < state.shares ? maxRedeem : state.shares;
}
```

`AutoLend.sol::forceExit` L381-L417: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/automators/AutoLend.sol?lines=381,417
```solidity
uint256 sharesToRedeem = _redeemableShares(state);
uint256 residualShares = state.shares - sharesToRedeem;
...
custodiedShares[state.vault] -= state.shares;
uint256 redeemedAmount =
    sharesToRedeem > 0 ? IERC4626(state.vault).redeem(sharesToRedeem, address(this), address(this)) : 0;
...
if (residualShares > 0) {
    SafeERC20.safeTransfer(IERC20(state.vault), posOwner, residualShares);
}
```

`AutoLend.sol::withdraw` L262-L272: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/automators/AutoLend.sol?lines=262,272
```solidity
uint256 sharesToRedeem = _redeemableShares(state);
if (sharesToRedeem == 0) {
    revert NoRedeemableShares();
}
...
custodiedShares[state.vault] -= sharesToRedeem;
uint256 redeemedAmount = IERC4626(state.vault).redeem(sharesToRedeem, address(this), address(this));
```

The hook twin of both functions did not get this fix. `autoLendForceExit` reads the full recorded `autoLendShares` and redeems all of them in a single call. There is no `maxRedeem` cap, no try/catch, and no path that hands the remaining shares to the owner:

`RevertHookAutoLendActions.sol::autoLendForceExit` L278-L284: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/hook/RevertHookAutoLendActions.sol?lines=278,284
```solidity
PositionState storage state = _positionStates[tokenId];
uint256 shares = state.autoLendShares;
address autoLendToken = state.autoLendToken;
uint256 autoLendAmount = state.autoLendAmount;
if (shares > 0) {
    Currency lendCurrency = Currency.wrap(autoLendToken);
    uint256 redeemedAmount = IERC4626(state.autoLendVault).redeem(shares, address(this), address(this));
```

The automatic withdraw has the same shape. When the price crosses the withdraw trigger, `_handleAutoLend` passes the full `autoLendShares` to `autoLendWithdraw`, which tries to redeem all of them. If the vault refuses, the failure is caught and only events are emitted:

`RevertHookExecution.sol::_handleAutoLend` L120-L123: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/hook/RevertHookExecution.sol?lines=120,123
```solidity
uint256 shares = _positionStates[tokenId].autoLendShares;
bytes memory data = shares > 0
    ? abi.encodeCall(autoLendActions.autoLendWithdraw, (poolKey, tokenId, shares))
    : abi.encodeCall(autoLendActions.autoLendDeposit, (poolKey, tokenId, isUpperTrigger));
```

`RevertHookAutoLendActions.sol::autoLendWithdraw` L378-L387: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/hook/RevertHookAutoLendActions.sol?lines=378,387
```solidity
function autoLendWithdraw(PoolKey calldata poolKey, uint256 tokenId, uint256 shares) external {
    PositionState storage state = _positionStates[tokenId];

    try IERC4626(state.autoLendVault).redeem(shares, address(this), address(this)) returns (uint256 amount) {
        _processLendWithdraw(poolKey, tokenId, state.autoLendToken, amount, state.autoLendAmount);
    } catch (bytes memory reason) {
        emit HookAutoLendFailed(state.autoLendVault, Currency.wrap(state.autoLendToken), reason);
        emit HookActionFailed(tokenId, Mode.AUTO_LEND);
    }
}
```

With `V4Vault` as the lend vault, the redeemable amount is limited by the vault's free cash. Lenders' assets are lent out to borrowers, and `maxRedeem` returns the smaller of the holder's share balance and the shares worth the cash the vault actually holds. `_withdraw` reverts with `InsufficientLiquidity` whenever the requested assets exceed that cash:

`V4Vault.sol::maxRedeem` L415-L431: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/vault/V4Vault.sol?lines=415,431
```solidity
function maxRedeem(address owner) external view override returns (uint256) {
    (uint256 debtExchangeRateX96, uint256 lendExchangeRateX96) = _calculateGlobalInterest();
    if (lendExchangeRateX96 == 0) {
        return 0;
    }

    uint256 ownerShareBalance = balanceOf(owner);

    (uint256 balance,) = _getBalanceAndReserves(debtExchangeRateX96, lendExchangeRateX96);
    uint256 shareBalance = _convertToShares(balance, lendExchangeRateX96, Math.Rounding.Floor);

    if (shareBalance > ownerShareBalance) {
        return ownerShareBalance;
    } else {
        return shareBalance;
    }
}
```

`V4Vault.sol::_withdraw` L1229-L1232: https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/src/vault/V4Vault.sol?lines=1229,1232
```solidity
(uint256 balance,) = _getBalanceAndReserves(newDebtExchangeRateX96, newLendExchangeRateX96);
if (balance < assets) {
    revert InsufficientLiquidity();
}
```

This is the exact state [V4LE-96](https://cantina.xyz/code/e275368c-547d-4d91-a418-053ad31082a8/docs/audit-scan2-findings.md?lines=27,27) describes, and it is normal for a lending pool. The interest rate model is built to keep utilization near its kink, where only a minority of deposits sits in the vault as cash. Suppose a hook-managed AUTO_LEND position holds shares worth more than the vault's current free cash. If its owner calls `autoLendForceExit`, the full `redeem` reverts with `InsufficientLiquidity`, so the whole call reverts and the owner receives nothing. The automator twin in the same state would pay out the cash that is available and transfer the remaining shares. If the price instead returns to the withdraw zone, `autoLendWithdraw` asks for all shares, the redeem reverts, and the hook only emits `HookAutoLendFailed` and `HookActionFailed`. The position stays lent with zero liquidity, and its shares stay in hook custody. The owner also cannot take the shares out and wait in the vault as a normal lender. The hook never transfers them out, and `_sweepableBalance` subtracts `_custodiedShares` from every sweep, so no other path releases them either. The owner's principal therefore depends entirely on the vault's free cash rising above the full position value at the moment the owner calls `autoLendForceExit`. Until that happens, neither a partial exit nor a share transfer is possible. A borrower, including one who borrows on purpose to drain the cash, can hold the vault in that state.

So the V4LE-96 fix is incomplete: it covers the operator-driven `AutoLend`, while the hook-driven twin, which is the path used by the deployed RevertHook with the protocol's own `V4Vault` as lend vault, still assumes the full share balance is always redeemable.

## Impact Explanation
Medium. The consequence is the one V4LE-96 describes, which the previous review rated Medium and the team fixed: a lent position's principal is stuck behind the lend vault's withdrawal limit. The fix only reached the operator-driven automator, while the hook path, which the deployment wires to the protocol's own `V4Vault`, still has the original behavior.

For a hook-managed AUTO_LEND position whose value is above the vault's free cash, every way out is closed at the same time. `autoLendForceExit`, the owner's only manual exit, reverts as a whole, so the owner cannot take even the part of the principal the vault could pay. The automatic withdraw fails inside the swap and is not retried, because the hook does not re-arm a trigger whose action failed. The shares never leave the hook either: the hook has no path that transfers them to the owner, and every balance sweep subtracts `_custodiedShares`. The owner therefore cannot hold the shares and wait like any other lender, sell them, or redeem them in parts as cash comes back. During the whole period the NFT has zero liquidity and earns no LP fees, even after the price has returned to the range the owner chose to provide liquidity in.

The duration is not under the owner's control. It ends only when the vault's free cash rises above the full value of the position at the moment the owner calls `autoLendForceExit`. Smaller positions and ordinary lenders can withdraw in parts in the meantime and take the incoming cash first, so the larger the hook position, the longer it stays frozen. The principal is not lost: the shares keep accruing lending interest and the exit succeeds once enough cash is in the vault. The impact is a freeze of user principal of unbounded length, together with lost LP fees, not a direct theft.

## Likelihood Explanation
High. No attacker and no unusual configuration is needed. The deployment scripts register `V4Vault` as the hook's lend vault, and `V4Vault.maxRedeem` is limited by the vault's cash by design, so a full redemption of a large position fails whenever the cash is below its value.

That condition is the vault's normal operating state. The deployed interest rate model keeps borrowing cheap up to the kink and makes it steep after, which drives utilization toward the kink, set at 80% in the deployment scripts. At utilization `U` the free cash is about `(1 − U)` of the supplied assets, so near the kink only about a fifth of the vault is redeemable at any time. Every hook AUTO_LEND position worth more than that fifth is frozen, and smaller ones are frozen whenever other lenders, or other hook positions, have already taken part of that cash. Any borrower can also keep the vault in this state by borrowing the remaining cash, within the vault's daily debt limit, although the case does not depend on such behavior.

## Proof of Concept
The setup uses one `V4Vault` as the lend vault for both the hook and the `AutoLend` automator. userA and userB hold identical positions: userA's is lent through the hook, userB's through the automator. A borrower then draws the vault's cash down below the value of either lent position.

The test first moves the price back across userA's withdraw trigger and checks that the hook's redeem fails with `InsufficientLiquidity` and that only `HookAutoLendFailed` and `HookActionFailed` are emitted. userA then calls `autoLendForceExit`, which reverts with `InsufficientLiquidity`. The test checks that userA's position is still lent with zero liquidity, that the hook still holds all of its shares, that userA received neither currency1 nor vault shares, and that the vault's cash did not move. Under the same vault state userB calls the automator's `forceExit`, which succeeds: userB receives the currency1 the vault can pay plus the remaining vault shares, which together equal userB's full share balance, and the automator clears userB's lend state.

Create a new file `test/POC_HookAutoLendUncappedRedeemFreezesPrincipal.t.sol` and paste the code below into it:

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.30;

import {Vm} from "forge-std/Vm.sol";
import {IERC20} from "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import {IERC721} from "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import {IERC4626} from "@openzeppelin/contracts/interfaces/IERC4626.sol";
import {IHooks} from "@uniswap/v4-core/src/interfaces/IHooks.sol";
import {Hooks} from "@uniswap/v4-core/src/libraries/Hooks.sol";
import {PoolKey} from "@uniswap/v4-core/src/types/PoolKey.sol";
import {PoolId, PoolIdLibrary} from "@uniswap/v4-core/src/types/PoolId.sol";
import {Currency} from "@uniswap/v4-core/src/types/Currency.sol";
import {TickMath} from "@uniswap/v4-core/src/libraries/TickMath.sol";
import {StateLibrary} from "@uniswap/v4-core/src/libraries/StateLibrary.sol";
import {Constants} from "@uniswap/v4-core/test/utils/Constants.sol";
import {Actions} from "@uniswap/v4-periphery/src/libraries/Actions.sol";
import {IWETH9} from "@uniswap/v4-periphery/src/interfaces/external/IWETH9.sol";

import {RevertHook} from "src/RevertHook.sol";
import {RevertHookState} from "src/hook/RevertHookState.sol";
import {PositionModeFlags} from "src/hook/lib/PositionModeFlags.sol";
import {V4Vault} from "src/vault/V4Vault.sol";
import {InterestRateModel} from "src/vault/InterestRateModel.sol";
import {AutoLend} from "src/automators/AutoLend.sol";
import {Constants as RevertConstants} from "src/shared/Constants.sol";

import {BaseTest} from "./utils/BaseTest.sol";
import {MockV4Oracle} from "./utils/MockV4Oracle.sol";
import {MockERC4626Vault} from "./utils/MockERC4626Vault.sol";

contract POC_HookAutoLendUncappedRedeemFreezesPrincipal is BaseTest {
    using PoolIdLibrary for PoolKey;

    // liquidity of the other LPs' full-range position
    uint128 constant OTHER_LP_FULL_RANGE_LIQUIDITY = 100e18;
    // liquidity of each of the userA and userB positions, same range [-spacing, spacing]
    uint128 constant USER_LIQUIDITY = 100e18;
    // liquidity of the borrower's full-range collateral position
    uint128 constant BORROWER_LIQUIDITY = 1e18;
    // collateral value the mock oracle reports for the borrower's position
    uint256 constant BORROWER_COLLATERAL_VALUE = 100 ether;
    // currency1 deposited into the V4Vault by an ordinary lender
    uint256 constant LENDER_DEPOSIT = 1 ether;
    // hook AUTO_LEND tolerance: deposit at tickUpper + 2 * tolerance, withdraw back at tickUpper + tolerance
    int24 constant AUTO_LEND_TOLERANCE = 60;
    // currency1 / currency0 sold by each small swap that moves the price
    uint256 constant SWAP_STEP = 1e17;

    Currency currency0;
    Currency currency1;
    PoolKey poolKey;
    PoolId poolId;
    RevertHook hook;
    MockV4Oracle v4Oracle;
    V4Vault vault;
    AutoLend autoLend;

    address userA = makeAddr("userA");
    address userB = makeAddr("userB");
    address borrower = makeAddr("borrower");
    address operator = makeAddr("operator");

    uint256 userAId; // userA's position, AUTO_LEND through RevertHook
    uint256 userBId; // userB's position, AUTO_LEND through the AutoLend automator
    uint256 borrowerId; // borrower's collateral position in the V4Vault

    function setUp() public {
        // deploy PoolManager, PositionManager, routers and two tokens
        deployArtifactsAndLabel();
        (currency0, currency1) = deployCurrencyPair();
        // deploy the mock oracle and RevertHook using it
        v4Oracle = new MockV4Oracle(positionManager);
        _deployRevertHook();

        // create the pool with RevertHook at price 1 (tick 0)
        poolKey = PoolKey(currency0, currency1, 3000, 60, IHooks(address(hook)));
        poolId = poolKey.toId();
        poolManager.initialize(poolKey, Constants.SQRT_PRICE_1_1);
        v4Oracle.setPoolKey(Currency.unwrap(currency0), Currency.unwrap(currency1), poolKey);
        int24 spacing = poolKey.tickSpacing;
        // mint the other LPs' full-range position
        _mintPositionWithLiquidity(
            TickMath.minUsableTick(spacing), TickMath.maxUsableTick(spacing), OTHER_LP_FULL_RANGE_LIQUIDITY, address(this)
        );

        // deploy the V4Vault lending currency1, as in the deployment scripts
        vault = new V4Vault(
            "Revert Lend",
            "rL",
            Currency.unwrap(currency1),
            positionManager,
            new InterestRateModel(0, 0, 0, 0),
            v4Oracle,
            IWETH9(address(0))
        );
        uint32 collateralFactor = uint32((uint256(1) << 32) * 9 / 10);
        vault.setTokenConfig(Currency.unwrap(currency0), collateralFactor, type(uint32).max);
        vault.setTokenConfig(Currency.unwrap(currency1), collateralFactor, type(uint32).max);
        vault.setLimits(0, 100 ether, 100 ether, 100 ether, 100 ether);
        vault.setHookAllowList(address(hook), true);
        vault.setTransformer(address(hook), true);
        hook.setVault(address(vault));

        // hook lends currency1 into the V4Vault, currency0 into a plain ERC4626 vault
        hook.setAutoLendVault(Currency.unwrap(currency1), IERC4626(address(vault)));
        hook.setAutoLendVault(
            Currency.unwrap(currency0),
            IERC4626(address(new MockERC4626Vault(IERC20(Currency.unwrap(currency0)), "Token0 Vault", "v0")))
        );

        // deploy the AutoLend automator, lending currency1 into the same V4Vault
        autoLend = new AutoLend(
            positionManager, address(swapRouter), makeAddr("zeroxAllowanceHolder"), permit2, v4Oracle, operator, makeAddr("protocolFeeRecipient")
        );
        autoLend.setAutoLendVault(Currency.unwrap(currency1), IERC4626(address(vault)));

        // ordinary lender deposits currency1 into the V4Vault
        IERC20(Currency.unwrap(currency1)).approve(address(vault), LENDER_DEPOSIT);
        vault.deposit(LENDER_DEPOSIT, address(this));

        // mint the same position for userA and userB
        userAId = _mintPositionWithLiquidity(-spacing, spacing, USER_LIQUIDITY, userA);
        userBId = _mintPositionWithLiquidity(-spacing, spacing, USER_LIQUIDITY, userB);

        // userA turns on AUTO_LEND in RevertHook
        vm.startPrank(userA);
        IERC721(address(positionManager)).setApprovalForAll(address(hook), true);
        hook.setPositionConfig(userAId, _hookAutoLendConfig());
        vm.stopPrank();

        // userB turns on AUTO_LEND in the AutoLend automator
        vm.startPrank(userB);
        IERC721(address(positionManager)).setApprovalForAll(address(autoLend), true);
        autoLend.configToken(userBId, AutoLend.PositionConfig(true, 0, 0, 0, 0, 0));
        vm.stopPrank();

        // the price rises above both ranges, the hook lends userA's currency1 inside the swap
        _swapUntilTickAtLeast(spacing + 2 * AUTO_LEND_TOLERANCE + spacing);
        // the operator lends userB's currency1 through the automator
        vm.prank(operator);
        autoLend.deposit(AutoLend.DepositParams(userBId, 0, 0, block.timestamp, "", 0));

        // both positions are now lent into the V4Vault with zero liquidity
        assertGt(_hookLentShares(userAId), 0, "A lent through the hook");
        assertGt(_automatorLentShares(userBId), 0, "B lent through the automator");
        assertEq(positionManager.getPositionLiquidity(userAId), 0, "A liquidity removed");
        assertEq(positionManager.getPositionLiquidity(userBId), 0, "B liquidity removed");

        // borrower puts a position in the vault and borrows until the vault cash is half of userA's lent amount
        borrowerId = _mintPositionWithLiquidity(
            TickMath.minUsableTick(spacing), TickMath.maxUsableTick(spacing), BORROWER_LIQUIDITY, borrower
        );
        v4Oracle.setMockPositionValue(BORROWER_COLLATERAL_VALUE);
        uint256 cashLeft = _hookLentAmount(userAId) / 2;
        vm.startPrank(borrower);
        IERC721(address(positionManager)).approve(address(vault), borrowerId);
        vault.create(borrowerId, borrower);
        vault.borrow(borrowerId, currency1.balanceOf(address(vault)) - cashLeft);
        vm.stopPrank();

        // the vault still holds some cash, less than either lent position is worth
        assertGt(currency1.balanceOf(address(vault)), 0, "vault holds some cash");
        assertLt(
            currency1.balanceOf(address(vault)), vault.convertToAssets(_hookLentShares(userAId)), "cash below A's lent value"
        );
        assertLt(
            currency1.balanceOf(address(vault)), vault.convertToAssets(_automatorLentShares(userBId)), "cash below B's lent value"
        );
    }

    function test_hookAutoLendFrozen_automatorTwinExits() public {
        uint256 userAShares = _hookLentShares(userAId);
        uint256 hookVaultSharesBefore = vault.balanceOf(address(hook));
        uint256 userACurrency1Before = currency1.balanceOf(userA);
        uint256 vaultCashBefore = currency1.balanceOf(address(vault));

        ////////////////////////////////////////////////////////////////////////////////////////////////////
        // userA (RevertHook): automatic withdraw and forceExit both fail
        ////////////////////////////////////////////////////////////////////////////////////////////////////

        // the price falls back across the hook's withdraw trigger, the hook tries to redeem all of userA's shares
        vm.recordLogs();
        _swapUntilTickBelow(poolKey.tickSpacing + AUTO_LEND_TOLERANCE);
        Vm.Log[] memory logs = vm.getRecordedLogs();

        // the redeem reverted with InsufficientLiquidity and the hook only emitted the failure events
        assertTrue(_hookAutoLendFailedEmitted(logs), "hook redeem failed with InsufficientLiquidity");
        assertTrue(_hookActionFailedEmitted(logs, userAId), "AUTO_LEND action failed for A");

        // userA calls forceExit, it reverts because the hook asks the vault for all shares at once
        vm.prank(userA);
        vm.expectRevert(RevertConstants.InsufficientLiquidity.selector);
        hook.autoLendForceExit(userAId);

        // userA's position is still lent with zero liquidity, all shares still held by the hook
        assertEq(_hookLentShares(userAId), userAShares, "A still lent, shares unchanged");
        assertEq(positionManager.getPositionLiquidity(userAId), 0, "A liquidity still zero");
        assertEq(vault.balanceOf(address(hook)), hookVaultSharesBefore, "hook still custodies A's shares");
        // userA received nothing: no currency1 and no vault shares
        assertEq(currency1.balanceOf(userA), userACurrency1Before, "A received no currency1");
        assertEq(vault.balanceOf(userA), 0, "A holds no vault shares");
        // the vault cash did not move
        assertEq(currency1.balanceOf(address(vault)), vaultCashBefore, "vault cash unchanged");

        ////////////////////////////////////////////////////////////////////////////////////////////////////
        // userB (AutoLend automator): forceExit succeeds under the same vault state
        ////////////////////////////////////////////////////////////////////////////////////////////////////

        uint256 userBShares = _automatorLentShares(userBId);
        uint256 userBCurrency1Before = currency1.balanceOf(userB);

        // userB calls the automator's forceExit
        vm.prank(userB);
        autoLend.forceExit(userBId);

        // userB received the cash the vault could pay plus the remaining vault shares
        uint256 userBCurrency1Received = currency1.balanceOf(userB) - userBCurrency1Before;
        uint256 userBResidualShares = vault.balanceOf(userB);
        assertGt(userBCurrency1Received, 0, "B received the redeemable currency1");
        assertGt(userBResidualShares, 0, "B received the residual vault shares");
        assertEq(
            vault.convertToShares(userBCurrency1Received) + userBResidualShares,
            userBShares,
            "B's whole entitlement left the automator"
        );
        // the automator released userB's lend state
        assertEq(_automatorLentShares(userBId), 0, "B lend state cleared");
    }

    ////////////////////////////////////////////////////////////////////////////////////////////////////
    ////// helper function //////
    ////////////////////////////////////////////////////////////////////////////////////////////////////

    // deploy the full RevertHook stack at an address carrying the hook's permission flags
    function _deployRevertHook() internal {
        address flags = address(
            uint160(
                Hooks.AFTER_INITIALIZE_FLAG | Hooks.BEFORE_SWAP_FLAG | Hooks.AFTER_SWAP_FLAG
                    | Hooks.BEFORE_ADD_LIQUIDITY_FLAG | Hooks.AFTER_ADD_LIQUIDITY_FLAG
                    | Hooks.BEFORE_REMOVE_LIQUIDITY_FLAG | Hooks.AFTER_REMOVE_LIQUIDITY_FLAG
                    | Hooks.AFTER_ADD_LIQUIDITY_RETURNS_DELTA_FLAG | Hooks.AFTER_REMOVE_LIQUIDITY_RETURNS_DELTA_FLAG
            ) ^ (0x4444 << 144)
        );
        hook = deployRevertHookStack(flags, v4Oracle, makeAddr("protocolFeeRecipient")).hook;
    }

    // mint a new LP NFT to owner holding `liquidity` in [lower, upper], paid by this test contract
    function _mintPositionWithLiquidity(int24 lower, int24 upper, uint128 liquidity, address owner)
        internal
        returns (uint256 id)
    {
        bytes memory actions = abi.encodePacked(uint8(Actions.MINT_POSITION), uint8(Actions.SETTLE_PAIR));
        bytes[] memory params = new bytes[](2);
        params[0] = abi.encode(
            poolKey, lower, upper, liquidity, type(uint128).max, type(uint128).max, owner, Constants.ZERO_BYTES
        );
        params[1] = abi.encode(poolKey.currency0, poolKey.currency1);
        positionManager.modifyLiquidities(abi.encode(actions, params), block.timestamp);
        id = positionManager.nextTokenId() - 1;
    }

    // hook config: AUTO_LEND only
    function _hookAutoLendConfig() internal pure returns (RevertHookState.PositionConfig memory config) {
        config.modeFlags = PositionModeFlags.MODE_AUTO_LEND;
        config.autoExitTickLower = type(int24).min;
        config.autoExitTickUpper = type(int24).max;
        config.autoExitSwapOnLowerTrigger = true;
        config.autoExitSwapOnUpperTrigger = true;
        config.autoLendToleranceTick = AUTO_LEND_TOLERANCE;
    }

    // sell currency1 in small steps until the pool tick is at least `targetTick`
    function _swapUntilTickAtLeast(int24 targetTick) internal {
        while (_currentTick() < targetTick) {
            _swap(false, SWAP_STEP);
        }
    }

    // sell currency0 in small steps until the pool tick is below `targetTick`
    function _swapUntilTickBelow(int24 targetTick) internal {
        while (_currentTick() >= targetTick) {
            _swap(true, SWAP_STEP);
        }
    }

    // this test contract swaps `amountIn` on the hooked pool
    function _swap(bool zeroForOne, uint256 amountIn) internal {
        swapRouter.swapExactTokensForTokens({
            amountIn: amountIn,
            amountOutMin: 0,
            zeroForOne: zeroForOne,
            poolKey: poolKey,
            hookData: Constants.ZERO_BYTES,
            receiver: address(this),
            deadline: block.timestamp
        });
    }

    function _currentTick() internal view returns (int24 tick) {
        (, tick,,) = StateLibrary.getSlot0(poolManager, poolId);
    }

    // vault shares the hook records for a lent position
    function _hookLentShares(uint256 id) internal view returns (uint256 shares) {
        (,,,, shares,,,) = hook.positionStates(id);
    }

    // currency1 amount the hook recorded as lent for a position
    function _hookLentAmount(uint256 id) internal view returns (uint256 amount) {
        (,,,,, amount,,) = hook.positionStates(id);
    }

    // vault shares the automator records for a lent position
    function _automatorLentShares(uint256 id) internal view returns (uint256 shares) {
        (, shares,,) = autoLend.lendStates(id);
    }

    // true if the logs hold HookAutoLendFailed(vault, currency1, InsufficientLiquidity) emitted by the hook
    function _hookAutoLendFailedEmitted(Vm.Log[] memory logs) internal view returns (bool) {
        bytes32 topic = keccak256("HookAutoLendFailed(address,address,bytes)");
        bytes memory expectedReason = abi.encodeWithSelector(RevertConstants.InsufficientLiquidity.selector);
        for (uint256 i; i < logs.length; ++i) {
            if (logs[i].emitter == address(hook) && logs[i].topics[0] == topic) {
                (address lendVault, Currency currency, bytes memory reason) =
                    abi.decode(logs[i].data, (address, Currency, bytes));
                if (lendVault == address(vault) && currency == currency1 && keccak256(reason) == keccak256(expectedReason)) {
                    return true;
                }
            }
        }
        return false;
    }

    // true if the logs hold HookActionFailed(id, AUTO_LEND) emitted by the hook
    function _hookActionFailedEmitted(Vm.Log[] memory logs, uint256 id) internal view returns (bool) {
        bytes32 topic = keccak256("HookActionFailed(uint256,uint8)");
        for (uint256 i; i < logs.length; ++i) {
            if (
                logs[i].emitter == address(hook) && logs[i].topics.length > 1 && logs[i].topics[0] == topic
                    && uint256(logs[i].topics[1]) == id
                    && abi.decode(logs[i].data, (uint8)) == uint8(RevertHookState.Mode.AUTO_LEND)
            ) {
                return true;
            }
        }
        return false;
    }
}
```

## Recommendation
Apply the V4LE-96 fix to the hook twin. In `autoLendForceExit`, redeem only what the vault allows, release the whole custody record, and transfer the remaining vault shares to the owner, as `AutoLend.forceExit` does:

```diff
+import {FullMath} from "@uniswap/v4-core/src/libraries/FullMath.sol";
...
     function autoLendForceExit(uint256 tokenId) external {
         address owner = _getOwner(tokenId, true);
         if (msg.sender != owner) revert Unauthorized();

         (PoolKey memory poolKey,) = positionManager.getPoolAndPositionInfo(tokenId);
         _removePositionTriggers(tokenId, poolKey);

         PositionState storage state = _positionStates[tokenId];
         uint256 shares = state.autoLendShares;
         address autoLendToken = state.autoLendToken;
         uint256 autoLendAmount = state.autoLendAmount;
         if (shares > 0) {
             Currency lendCurrency = Currency.wrap(autoLendToken);
-            uint256 redeemedAmount = IERC4626(state.autoLendVault).redeem(shares, address(this), address(this));
-            (, uint256 protocolFee) = _processLendingGain(redeemedAmount, autoLendAmount);
+            IERC4626 lendVault = IERC4626(state.autoLendVault);
+            uint256 maxRedeem = lendVault.maxRedeem(address(this));
+            uint256 sharesToRedeem = maxRedeem < shares ? maxRedeem : shares;
+            uint256 residualShares = shares - sharesToRedeem;
+            uint256 redeemedAmount =
+                sharesToRedeem > 0 ? lendVault.redeem(sharesToRedeem, address(this), address(this)) : 0;
+            uint256 principalRedeemed = FullMath.mulDiv(autoLendAmount, sharesToRedeem, shares);
+            (, uint256 protocolFee) = _processLendingGain(redeemedAmount, principalRedeemed);
             NativeAssetLib.unwrapIfNative(weth, lendCurrency, redeemedAmount);
             _resetAutoLendState(tokenId);
             _disablePosition(tokenId);
             _sendLendingProtocolFee(tokenId, poolKey, lendCurrency, protocolFee);
             _sendLeftoverTokens(tokenId, poolKey.currency0, poolKey.currency1, owner);
+            if (residualShares > 0) {
+                SafeERC20.safeTransfer(IERC20(address(lendVault)), owner, residualShares);
+            }

-            emit AutoLendForceExit(tokenId, lendCurrency, redeemedAmount, shares);
+            emit AutoLendForceExit(tokenId, lendCurrency, redeemedAmount, sharesToRedeem);
             return;
         }
```

For the automatic path, mirror `AutoLend.withdraw`: have `_handleAutoLend` pass `min(autoLendShares, maxRedeem)` to `autoLendWithdraw`, and let `_processLendWithdraw` re-add the redeemed part while keeping the remaining shares, custody record and withdraw trigger for a later swap instead of calling `_resetAutoLendState` on the whole position.
