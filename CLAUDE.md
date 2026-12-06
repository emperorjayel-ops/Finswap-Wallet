# CLAUDE.md — FinSwap Wallet

Created by OPS' Broker

## Project

**FinSwap Wallet** — FinSwap's own self-custody wallet app, built by OMNI-PRESENT SOLUTIONS, INC from the open-source Bitcoin/Counterparty stack (FreeWallet tradition) for people who do not have a wallet. Owner: Honorable Jay Ladon Dickey Sr. EL. Google Play package: `com.omnipresentsolutions.finswapwallet` (staged; not submitted).

## Tech in this folder

- `index.html` — the entire app: one self-contained HTML file (HTML/CSS/JavaScript inline, no build step, no framework, no server). It includes a compact pure-JS implementation of BIP39/BIP32/BIP44/BIP84, secp256k1, ECDSA (RFC6979), legacy + SegWit transaction signing, and a QR encoder. SHA-512/HMAC/PBKDF2 use WebCrypto.
- `privacy.html` — hosted privacy policy page for the Play Store listing.
- `assets/wallet-mark.png` — the wallet mark.
- `README.md` — project note. Keep it accurate when behavior changes.

There is no backend. Wallets live only in the device's local storage.

## Standing rules (apply to every change)

- **Self-custody, absolute:** keys and recovery phrases are created and stored ONLY on the user's device. Never transmit, log, or store them server-side; never ask for a phrase anywhere except the in-app on-device recovery flow.
- **Cross-platform, no exceptions:** must work on the owner's Samsung Galaxy S9 (SM-G960U), iPhones (Safari/WebKit), all other phones, and laptops/desktops. Responsive at every width; runtime feature detection and graceful fallbacks.
- **Branding:** FinSwap's OWN wallet mark — the gold Bitcoin coin / 24K gold bar / USD with circular exchange arrows. Do NOT use the Excalibur Line mark on the wallet (Jay reversed that explicitly, 2026-11-21). FinSwap colors only.
- **Presentation:** NYSE-style exchange clarity plus clean member-banking calm (Navy Federal style as a *feel* — original design only, no copied logos/trademarks). Numbers forward, compact, professional.
- **Navigation (Jay, 2026-12-06):** every link/button opens its own dedicated page view (hash page router; browser Back works). No in-page anchor scrolling. The only scroll-to-top is the floating Back-to-top button that appears after scrolling.
- **Discreet connections (Jay, 2026-12-06):** no screens filled with app-to-app connection verbiage. Family-app links live behind one small "Connections" link in the footer by the All Rights Reserved line, opening a dedicated page. Wallet/account functions stay normal and clear.
- **Copy rule:** user-facing copy explains what the visitor is looking at — never narrate instructions or directions given to the builder.
- **Fees / no money talk on public pages (Jay, 2026-12-06):** the FinSwap swap fee is **0.25%**, stated in the Wallet Terms Agreement (`#/terms`, accepted on first use with checkbox + name before wallet creation/recovery activates; acceptance recorded device-locally and labeled as such) and shown in the swap flow itself at the moment of a swap. It must NOT appear on public-facing or status pages. Straight sends carry no FinSwap fee; the Bitcoin network fee is shown at the live rate.
- **Honesty:** never present a demo, session-only, or unverified flow as live. The Status page states what is verified live and what is not; update it only when a flow is verified with a real transaction.
- **Assets:** BTC, XCP (presented as "Bitcoin credits (XCP)" per Jay), WEALTHTICKET, PERFECTCERTS, BRICSCOIN, and gold-backed Counterparty assets. WEALTHTICKET and PERFECTCERTS are the owner's confirmed Counterparty assets. BRICSCOIN's owner address is a different address the owner says is also his but is **not verified** — do not present BRICSCOIN as the owner's coin in public material until ownership is proven.
- **Credit:** the line "Created by OPS' Broker" stays in the files. Do not remove it, do not add any other creator name.

## Working notes

- The BIP39 English wordlist embedded in `index.html` is the official list (SHA-256 of the joined list: 2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda). Do not edit it.
- Wallet derivation: SegWit account at m/84'/0'/0'/0/0; Counterparty/legacy address at m/44'/0'/0'/0/0 of the same phrase (FreeWallet-compatible pattern).
- Test every change at phone width (Galaxy S9) and desktop width before calling it done. Report only completed, verified results.
