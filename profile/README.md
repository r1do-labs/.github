# R1DO

One passkey as the root of your identity, your data and your money.
No seed phrases, no servers holding your keys, and hybrid cryptography
(classical + post-quantum) built to be migrated as the field moves.

## Projects

| Repo | What it is |
|---|---|
| [wallet](https://github.com/r1do-labs/wallet) | Privacy-by-default, gasless Ethereum wallet unlocked by your passkey: Safe smart account (ERC-4337), hybrid stealth payments and a shielded side with Railgun. Live at [wallet.r1do.com](https://wallet.r1do.com). |
| [tools](https://github.com/r1do-labs/tools) | End-to-end encrypted notes, tasks and chat under the same passkey identity, peer to peer. Live at [r1do.com](https://r1do.com). |
| [passkey-wallet-recovery](https://github.com/r1do-labs/passkey-wallet-recovery) | Recoverable passkey smart wallets: rotate a lost WebAuthn signer without the old device, keeping the same address and funds. |
| [pq-dksap](https://github.com/r1do-labs/pq-dksap) | Research on quantum-safe stealth payments: ML-KEM to receive, ML-DSA to spend through EIP-8141 frame transactions. |

Also here, private for now: **brain**, the working memory and board of a human and Claude Code working on these projects.

## Principles

- Self-custody: your passkey is the root; we never hold your keys.
- Serverless where possible: what can run in your browser, does.
- Crypto-agility: every scheme is versioned so it can be replaced without losing your account.
