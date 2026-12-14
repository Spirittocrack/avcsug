> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# TDI — True Digital Intelligence

<img src="https://raw.githubusercontent.com/TDI-true-digital-intelligence/TDI-true-digital-intelligence/main/logo.png" width="75" alt="TDI" />

**Born on Trezor.** Every identity-defining transaction of TDI was signed on a **Trezor Model T** screen. No software keypair ever held the mint's authorities. Don't take our word for it—every image below corresponds to a command you can run yourself.

> Claim scope: **first documented Trezor-signed token creation on Solana** (not "first hardware wallet token ever" — Ledger predates that). Basis + citations: [CLAIM-BASIS.md](CLAIM-BASIS.md).

---

### The token is live. Supply 333,333 — held by one wallet.

![supply](screenshots/01-supply.png)

### The Trezor itself just answered. That key lives in hardware.

![device](screenshots/02-device-key.png)

*This command asks the connected device to derive its public key. It cannot succeed unless a real Trezor is plugged in over USB and answering.*

### The match: the device's key == every authority on-chain.

![authority](screenshots/03-authority-match.png)

*Mint authority: **None** (renounced — supply final forever). Freeze: **None** (never existed).
The keys that remain — fee, withdraw, metadata — all resolve to the Trezor.*

### Why it was "impossible": Trezor support was deleted from Solana's CLI for 5+ years.

![gap](screenshots/04-five-year-gap.png)

*Version-by-version receipts from the library's own source: [CLAIM-BASIS.md](CLAIM-BASIS.md#how-long-was-trezor-absent-primary-source-version-walk-oct-15-2026--docsrs-source-reads-of-locatorrs--github-tree-listings).*

### The fix: two dependency lines. Zero crypto code. 0 → 219 Trezor symbols.

![binary](screenshots/05-binary-proof.png)

*Rebuild it yourself in ~10 min: [trezor-mint-kit](https://github.com/TDI-true-digital-intelligence/T.D.I-Labs-Trezor-Mint-Kit)
(self-verifying build — fails loudly if the binary lacks Trezor support).*

### Genesis: 5 transactions, all hardware-signed, all on mainnet.

![genesis](screenshots/06-genesis.png)

*Full signatures + explorer-verifiable: [genesis.json](genesis.json) · [VERIFY-RECEIPTS.md](VERIFY-RECEIPTS.md) · run the whole proof: `bash proof.sh`*

### Not our word — Solscan's. Third-party explorer, real browser.

![solscan](screenshots/07-solscan.png)

*Solscan independently shows: **True Digital Intelligence (TDI)** · supply **333,333** · holders **1** ·
creator/authority `DbJ5op...e7W` (the Trezor key from shot 2) · Token-2022 extensions **TRUE**.
Verify yourself: https://solscan.io/token/3e2PYneVBXTyemNiSQ5VVkuYM4bYNPxLqvWkKjA5zXAM*

---

## The card

- **Mint:** `3e2PYneVBXTyemNiSQ5VVkuYM4bYNPxLqvWkKjA5zXAM`
- **Network:** Solana mainnet-beta · SPL Token-2022 (`TransferFeeConfig`, `MetadataPointer`, `TokenMetadata`)
- **Supply:** 333,333 TDI (6 decimals) — **final** (mint authority renounced, freeze never enabled)
- **Fee:** 1.93% per transfer (withdraw-withheld authority retained — fee revenue to the project)
- **Creator:** Trezor Model T, `usb://trezor?key=0/0`
- **Solscan:** https://solscan.io/token/3e2PYneVBXTyemNiSQ5VVkuYM4bYNPxLqvWkKjA5zXAM
- **Live proof (device + chain match):** [PROOF.md](PROOF.md)

## Credits & licenses

Built on infrastructure others made, used with gratitude and attribution:

- **Anza + Solana Labs + solana-program contributors** — the Token-2022 program and the `spl-token` CLI (Apache-2.0) TDI was created with
- **Trezor / Satoshilabs** — the Model T hardware that signed every genesis transaction; `trezor-client` (MIT)
- Build tooling + license details: [trezor-mint-kit](https://github.com/TDI-true-digital-intelligence/T.D.I-Labs-Trezor-Mint-Kit) (MIT + NOTICE)

This repository's contents: MIT — see [LICENSE](LICENSE).

---

*Created 2026-10-15 by Lord of Bits + ECHO Ultra - Master Control. Every signature above was
confirmed on a Trezor Model T screen.*


---

## Trademark notice

"Trezor" is a trademark of SatoshiLabs and "Solana" is a trademark of the Solana Foundation.
This project is an independent record of a token creation and is not affiliated with,
endorsed by, or sponsored by either.

## AI-assistance disclosure

This record was produced with AI assistance (agentic coding — Echo ULTRA / Master Control).
Every on-chain claim is independently verifiable via the receipts and proof script in this repo.
The human maintainer reviewed and signed every transaction on the Trezor Model T hardware wallet.

## Privacy

Nothing is collected. All data in this repo is public blockchain data plus local screenshots.

## Not financial advice

Nothing here is financial or legal advice. Token creation may have legal and tax consequences
in your jurisdiction (including Australia); you are solely responsible for compliance.


---

## Legal

**Owner.** T.D.I Labs (tdilabs.net) is the trading name of Robert Shields McDougall, sole trader, ABN 42 828 507 628, NSW, Australia. Contact: agenticdev@tdilabs.net.

**Copyright and what you may copy.** Unless a file in this repository says otherwise in writing, everything in this repository is © Robert Shields McDougall / T.D.I Labs and is protected by the *Copyright Act 1968* (Cth). You may read it, link to it, share the link, and copy the **ideas and design rules** it describes into your own projects. You may **not** copy our text, screenshots, images, logos or files wholesale, republish a repository as your own, or present our work as yours. "T.D.I Labs", "T.D.I Lab's Agentic OS", "THE GRID" and our logos are our trade marks (*Trade Marks Act 1995* (Cth)).

**No warranty.** Everything here is provided "as is", for information and showcase. To the extent permitted by the Australian Consumer Law, all other warranties are excluded; nothing here excludes any right you have under the Australian Consumer Law that cannot be excluded. "ADHD friendly" is a design statement, not a medical or accessibility-compliance claim.

**Affiliate links (sponsored).** Some squares on tdilabs.net are paid promotions. We are an affiliate of **Genspark** (Genspark AI / GenTeam) and **Meshy** (Meshy AI / conversational 3D creation), both via Impact.com, and of other programs we may join. If you click one of those squares and then buy from the brand, **we may earn a commission — it does not change what you pay**. Every affiliate square is marked "sponsored" / "AFFILIATE PARTNER". A commission never buys a positive statement. The brand, not us, sells to you; the brand's own terms, refunds and support apply.

**Third-party links.** Links to GitHub, LinkedIn, Instagram, X, WhatsApp, Telegram and the affiliate brands are not endorsements. We are not responsible for those sites' content, security or privacy practices.

**Your data.** An affiliate click tells Impact.com and the brand that you came from tdilabs.net (referring page, click id, IP, and a sale record if you buy). We are never told your name or email. Full details: [Privacy Policy](https://tdilabs.net/privacy).

**Full terms:** [tdilabs.net/terms](https://tdilabs.net/terms) · **Privacy:** [tdilabs.net/privacy](https://tdilabs.net/privacy)


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
