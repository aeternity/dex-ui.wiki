# Swap in uniswap

1. Select ExactIn or ExactOut (depends on which number the user entered and which number is calculated)
1. [Find all existing pairs by search for direct T1<-->T2 trades](https://github.com/Uniswap/interface/blob/878fc9cf4d7f9270d000d7277801ed955999509a/src/hooks/Trades.ts#L15) or via defined [base pairs](https://github.com/Uniswap/interface/blob/878fc9cf4d7f9270d000d7277801ed955999509a/src/constants/index.ts#L64) (eg. T1 --> WETH + WETH --> T2)
1. [Search all existing trade pairs for a path](https://github.com/Uniswap/interface/blob/878fc9cf4d7f9270d000d7277801ed955999509a/src/hooks/Trades.ts#L90) via the [sdk](https://github.com/Uniswap/v2-sdk/blob/main/src/entities/trade.ts#L228) with a maximum of 3 total trades
1. the [sdk](https://github.com/Uniswap/v2-sdk/blob/main/src/router.ts#L75) maps the trade request from the interface to actual contract calls in the [router](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router01.sol#L179)

A very condensed example can be seen here: https://github.com/jklepatch/eattheblocks/blob/master/screencast/217-uniswap-v2/javascript/index.js

## Adaptation for AE-DEX

1. Select ExactIn or ExactOut (depends on which number the user entered and which number is calculated)
1. Check if there is a pair that maps this exact trade
1. Execute trade directly via `swapExactETHForTokens`, `swapExactTokensForETH` or `swapTokensForExactTokens` 

# Add Liquidity

1. Grant the router an allowance for the desired token amount(s)
1. Call `addLiquidity` or `addLiquidityETH` with the according ratio defined by the pool
1. Ratio can be obtained `getAmountsIn`

# Remove Liquidity

1. Call `removeLiquidity` or `removeLiquidityETH` with the according ratio defined by the pool