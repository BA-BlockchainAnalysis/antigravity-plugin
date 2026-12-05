---
name: blockchainanalysis-compliance-gate
description: >-
  Check a wallet for stablecoin issuer freezes, sanctions, scam, phishing,
  exploit and mixer labels before sending funds to it, accepting funds from it,
  signing an approval or swapping with it. Use before any on-chain transfer to
  a counterparty that is not already trusted, or when the user asks whether an
  address is safe, frozen or sanctioned.
---

# BlockchainAnalysis.io compliance gate

Before value moves to or from an on-chain address that is not already trusted,
run this gate. It uses the read-only tools of this plugin's MCP server: no
account, no API key, no transaction sent.

## The gate

1. **`check_stablecoin_freeze`** `{ address, chain }`. Has a stablecoin issuer
   (Tether, Circle, Paxos, First Digital and others) blacklisted the address
   right now? Read directly from the issuer's contract on 15 chains.
   - Frozen: stop. Stablecoins sent to a frozen address are trapped.
   - `status: unverified`: no issuer contract could be read. Treat it as
     unknown, not as clear.

2. **`screen_agent_wallet`** `{ address, chain }`. A `clear` / `flagged` /
   `unknown` verdict with the top risk category, screened against
   BlockchainAnalysis.io entity labels (sanctions, scam, phishing, exploit,
   mixer) and live freeze state.
   - `flagged`: stop and show the user the category.
   - `unknown`: screening was unavailable. Do not treat it as clear.
   - `unverified_count` above zero: some labels accuse the address without
     verifiable evidence. They do not make the verdict `flagged`, but mention
     them to the user.

3. If a token is involved, also run **`check_token_security`** `{ token, chain }`
   (see the `blockchainanalysis-token-safety` skill).

For the history behind a freeze (every freeze, unfreeze and destroy event with
block, date and transaction), use **`get_freeze_events`** `{ address }`.

## Reading the results

- Results are observed facts and labels at check time, never the cause or
  intent behind them. Report them that way: "the address is blacklisted by
  Tether on Ethereum", not "the address belongs to a criminal".
- A `clear` verdict is not a guarantee that an address is safe. Say so when
  reporting it.
- Exchanges and other service labels do not flag a wallet on their own.
