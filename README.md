# Uniswap v3 WETH/USDC Pool Info Pack (Public)

Docs/data-only dossier for a complex Uniswap v3 AMM pool on Ethereum (WETH/USDC). No scanning scripts included.

## Target

- Factory: 0x1F98431c8aD98523631AE4a59f267346ea31F984
- Pool: 0x88e6a0c2ddd26feeb64f039a2c41296fcb3f5640
- Fee tier: 500

## Included

- Verified source code + ABIs for pool and factory in `contracts/`
- Address and reference docs in `docs/CONTRACT_ADDRESSES.md`
- On-chain snapshot report in `docs/FULL_INFO.md`
- Machine-readable full data in `data/FULL_INFO.json`

## Notes

- Pool address is derived on-chain via `UniswapV3Factory.getPool(WETH, USDC, fee)` and the highest-TVL fee tier among [500,3000,10000] is selected at snapshot time.
- TVL is based on on-chain ERC20 balances of the pool address and Chainlink pricing (WETH assumed equal to ETH/USD feed).
