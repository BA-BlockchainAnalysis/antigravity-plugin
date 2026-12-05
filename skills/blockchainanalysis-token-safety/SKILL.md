---
name: blockchainanalysis-token-safety
description: >-
  Check an ERC-20 token for honeypots, extreme transfer taxes, name or symbol
  impersonation and active mint authority before buying, swapping into or
  approving it, and audit a wallet's existing token approvals for risky
  spenders. Use before any buy, swap or approval of a token that has not been
  vetted, or when the user asks whether a token is safe or a honeypot.
---

# BlockchainAnalysis.io token safety

Before buying, swapping into or approving an ERC-20 token that has not been
vetted, check the token contract. These checks catch the traps that drain a
wallet on the next action:

- **Honeypots**: the buy works but the sell reverts, so the funds are stuck.
- **Extreme transfer taxes**: a large cut is taken on buy or sell.
- **Name or symbol impersonation**: a fake "USDC" or "WETH".
- **Active mint authority**: supply can be inflated after the buy.

The tools come from this plugin's MCP server. They are read-only and need no
account or API key.

## The checks

1. **`check_token_security`** `{ token, chain }`. Simulates a buy and a sell on
   the token's main DEXes (no transaction is sent) and reports observed facts:
   honeypot, transfer tax, name or symbol impersonation, active mint authority,
   cross-referenced against BlockchainAnalysis.io entity labels. Chains: `BASE`,
   `BSC`, `ETH`, `OPTIMISM`, `POLYGON`, `ARBITRUM`.
   - Sell simulation reverted: honeypot, do not buy.
   - Extreme tax or active mint authority: show it to the user before going on.

2. **`check_token_approvals`** `{ wallet }`. Ethereum only. Lists the wallet's
   active ERC-20 approvals and who can move its tokens, with each spender checked
   against entity labels (scam, phishing, exploit, sanctioned) and unlimited or
   stale allowances flagged. Nothing is revoked: tell the user which approvals
   look risky so they can revoke them in their own wallet.

## Reading the results

- The tools report observed facts (for example "sell simulation reverted"), not
  a verdict. Treat a reverted sell or an impersonated name as a hard stop.
- A result with no signals is not a guarantee: it only means these specific
  traps were not detected at check time. Say so when reporting a clean result.

## Related

To check the counterparty wallet itself (stablecoin freezes, sanctions, scam
labels), use the `blockchainanalysis-compliance-gate` skill.
