# Contracts

- [ ] Create WAE token contract that is based on AEX9 standard just with two additional methods: `deposit` and `withdraw` [reference implementation](https://github.com/Uniswap/v2-periphery/blob/master/contracts/test/WETH9.sol)
- [ ] Create a router contract to facilitate swaps & liquidity add / removal [reference implementation](https://github.com/Uniswap/v2-periphery/blob/master/contracts/UniswapV2Router01.sol) --> we decided on 01 because 02 only additionally facilitates a deflating tokens which are not implemented on ae anyways atm.