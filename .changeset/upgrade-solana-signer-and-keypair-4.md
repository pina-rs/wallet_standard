---
wallet_standard: major
wallet_standard_browser: major
---

# Upgrade `solana-keypair` and `solana-signer` to 4

Upgrades `solana-keypair` and `solana-signer` from `^3` to `^4` to remove `curve25519-dalek` 4.1.3 (`RUSTSEC-2026-0620`). This is a breaking public API change for consumers enabling the `solana` feature:

- `wallet_standard` publicly exposes `solana_signer::Signer` (re-exported via `wallet_standard::solana::prelude::Signer` and `wallet_standard::prelude::Signer`), `impl From<solana_signer::SignerError> for WalletError`, `impl WalletSolanaPubkey for solana_keypair::Keypair`, and `impl WalletSolanaSignMessage for solana_keypair::Keypair`.
- `wallet_standard_browser` re-exports `wallet_standard::*` and `wallet_standard::prelude::*`, so it exposes the same upgraded `solana-signer` and `solana-keypair` 4 types when `solana` is enabled.

Migration: update your direct `solana-signer` and `solana-keypair` dependencies to `4` so your types and trait implementations match the versions exposed by `wallet_standard` and `wallet_standard_browser`.
