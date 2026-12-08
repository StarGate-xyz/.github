# Stargate

**Non-custodial USDC payments on Stellar.** A merchant creates an invoice, the payer pays it from their own wallet, and Stargate confirms the payment from the ledger and notifies the merchant with a signed webhook. Stargate never holds a key that can move customer funds.

## How it works

1. Each invoice gets its own **muxed Stellar address (`M…`)**, so a payment identifies its invoice without a memo.
2. Before building a transaction, the API checks the payer against an on-chain **compliance contract**. A blocked address never receives a transaction to sign.
3. The payer signs in **Freighter**, **Albedo** or any **SEP-0007** mobile wallet and submits directly to **Horizon**.
4. A reconciler reads the ledger, checks the USDC issuer and the exact amount, and marks the invoice paid. Nothing else can mark an invoice paid.

## Repositories

| Repo | What it is | Status |
| --- | --- | --- |
| [stargate-contracts](https://github.com/StarGate-xyz/stargate-contracts) | Soroban contracts: compliance oracle, invoice escrow, 2-of-3 treasury | Compliance contract built, tested and [live on testnet](https://stellar.expert/explorer/testnet/contract/CDL7YB6VKSUX6IAIE2EXIBUIFZIVXEGWEBYZZ62IHPUHPNFAWFM4TOX2). Invoice and treasury not started |
| [stargate-backend](https://github.com/StarGate-xyz/stargate-backend) | NestJS API and Rust reconciler | Not started |
| [stargate-frontend](https://github.com/StarGate-xyz/stargate-frontend) | Merchant dashboard, hosted checkout, embeddable widget | Not started |

Pre-release and testnet only. Nothing here has been audited, so don't use it with real funds.

## Contributing

Start with [stargate-contracts](https://github.com/StarGate-xyz/stargate-contracts/blob/main/CONTRIBUTING.md). Report security problems privately through each repo's Security tab.
