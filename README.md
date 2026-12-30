# BlockchainAnalysis.io for Antigravity

Read-only on-chain compliance checks for crypto wallets and tokens, from
[BlockchainAnalysis.io](https://blockchainanalysis.io).

## What it does

- **Stablecoin freezes**: whether Tether, Circle, Paxos, First Digital or another
  issuer has blacklisted an address right now, read directly from the issuer's
  contract on 15 chains.
- **Freeze history**: every freeze, unfreeze and destroy event an issuer recorded
  on-chain for an address, with block, date and transaction.
- **Token security**: a simulated buy and sell of an ERC-20 token to surface
  honeypots, extreme transfer taxes, impersonation and active mint authority, on
  Ethereum, Base, BNB Chain, Optimism, Polygon and Arbitrum.
- **Token approvals**: which addresses can move a wallet's ERC-20 tokens on
  Ethereum, with risky or unlimited allowances flagged.
- **Wallet verdict**: clear, flagged or unknown, with the top risk category,
  screened against BlockchainAnalysis.io entity labels and live freeze state.

## What is included

- An MCP server, `https://blockchainanalysis.io/api/mcp/free` (Streamable HTTP),
  with five tools: `check_stablecoin_freeze`, `get_freeze_events`,
  `check_token_security`, `check_token_approvals`, `screen_agent_wallet`.
- Two skills:
  - `blockchainanalysis-compliance-gate`: check a counterparty wallet before
    funds move.
  - `blockchainanalysis-token-safety`: check a token before buying, swapping
    into or approving it.

## Setup

No account, API key or sign-in. Install the plugin and ask in plain language
with a wallet or token address.

To install it from this repository with the Antigravity CLI:

```
agy plugin install https://github.com/BA-BlockchainAnalysis/antigravity-plugin
```

## Example prompts

- "Is 0x12d66f87a04a9e220743712ce6d9bb1b5616b8fc frozen by any stablecoin issuer on Ethereum?"
- "Show the stablecoin freeze and unfreeze history of 0x12d66f87a04a9e220743712ce6d9bb1b5616b8fc."
- "Is this token safe to buy? 0xdac17f958d2ee523a2206206994597c13d831ec7 on Ethereum"
- "Which token approvals are open on Ethereum wallet 0x28c6c06298d514db089934071355e5743bf21d60?"
- "Give me a compliance verdict on wallet 0x12d66f87a04a9e220743712ce6d9bb1b5616b8fc on Ethereum."

## Limits

Results report observed on-chain facts and labels at check time, never the cause
or intent behind them. A result with no signals is not a guarantee that an
address or token is safe. The plugin only reads public blockchain data: it never
sends transactions, moves funds or revokes approvals.

## Links

- Documentation: https://blockchainanalysis.io/tools/mcp
- Support: https://blockchainanalysis.io/support
- Privacy policy: https://blockchainanalysis.io/privacy
- Terms: https://blockchainanalysis.io/terms
