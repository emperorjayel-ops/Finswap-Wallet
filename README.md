# FinSwap Wallet

Created by OPS' Broker

**FinSwap Wallet** — the self-custody wallet of FinSwap, built by OMNI-PRESENT SOLUTIONS, INC for people who do not yet have a wallet. Owner: Honorable Jay Ladon Dickey Sr. EL.

A single self-contained web app (`index.html`, no build step) in the same pattern as the sibling apps. It is built on the open-source Bitcoin stack (Bitcoin Core design + the Counterparty protocol, in the FreeWallet tradition) and runs on the Bitcoin blockchain.

## What it does

- Create a wallet on the device (BIP39 12-word recovery phrase, BIP84 SegWit + BIP44 legacy/Counterparty addresses) or recover one from its phrase.
- Hold multiple accounts on one device — different wallets and several of the same kind — with labels, active/default selection, rename, and remove.
- Receive BTC, XCP (Bitcoin credits), WEALTHTICKET, PERFECTCERTS, BRICSCOIN, and gold-backed Counterparty assets, with on-device QR codes.
- Balances read live from public Bitcoin (mempool.space) and Counterparty APIs.
- Send BTC: transaction built and signed on the device, broadcast to the Bitcoin network. Send Counterparty assets: composed through the public Counterparty API, signed on the device, broadcast.
- First use opens with a Wallet Terms Agreement (self-custody terms: the user holds their own keys/phrase, OPS cannot recover a lost phrase, public addresses only) that must be accepted — checkbox + name, recorded on the device only — before wallet creation or recovery activates. The swap fee is stated in that agreement and shown in the swap flow at the moment of a swap; it does not appear on public-facing or status pages.
- **Password-locked encrypted vault:** the wallet store (labels + recovery phrases) is never written to local storage in plain text. It is stored as one encrypted record (`fsww.vault.v1`): AES-GCM under a key derived from the user's wallet password (PBKDF2-SHA-256, 250,000 rounds, random salt, fresh IV per write; an encrypted check token proves a password right or wrong by decryption). The wallet opens locked; the password is required to unlock, to view a recovery phrase, and to sign/send. It locks manually (Lock buttons) and automatically after 5 minutes without use. Pre-vault plain-text stores (`fsww.v1`) are migrated on first run of the new build — the user sets a password, the store is re-saved encrypted, and the plain-text copy is deleted. A forgotten password can be bypassed only by removing the locked copy and recovering with the paper recovery phrase (funds stay on-chain). OPS cannot recover a lost password.

## Honesty status (December 6, 2026)

- Live and verified in testing: wallet creation/recovery (checked against published BIP39/BIP32/BIP44/BIP84 test vectors), addresses, QR generation, balance reads.
- Built but **not yet verified with a funded live payment**: BTC broadcast and Counterparty asset sends. The app's Status page says exactly this; a flow is only called live after a real transaction verifies it.
- Keys and recovery phrases never leave the device. Nothing is transmitted to or stored on any server of ours.

## Presentation rules

- NYSE-style exchange clarity + clean member-banking presentation (accounts and balances front and center). Original design only — no third-party logos or trademarks.
- Navigation is page-based: every link opens its own page view; no in-page anchor scrolling. The only scroll-to-top is the floating Back-to-top button.
- Family-app links are discreet: one small "Connections" link in the footer, opening its own page.

## Files

- `index.html` — the whole app.
- `privacy.html` — the hosted privacy policy for the Play Store listing.
- `assets/wallet-mark.png` — FinSwap's own wallet mark (gold Bitcoin coin / 24K gold bar / USD with circular exchange arrows).
- `CLAUDE.md` — project rules for future work on this app.
