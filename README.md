# Fennec

Independent builder shipping Fractal Bitcoin DeFi infrastructure and browser-native stealth & strategy games.

## Shipped Products

### [Fennec Swap](https://fennecfb.com)
Fractal Bitcoin DEX, fair-launch bonding-curve Launchpad, and Fennec ID recursive inscriptions ([repo](https://github.com/warninghejo-blip/fennec-swap) · [@FennecBTC](https://x.com/FennecBTC)).

- **DEX & Token Launchpad** — Swap FB, sFB, and BRC-20 assets via InSwap integration and launch tokens on a fair bonding curve with automatic DEX graduation.
- **BIP-322 & Reserve Accounting** — Open-source fail-closed BIP-322 signature verification (`P2WPKH`, `P2SH-P2WPKH`, Taproot `P2TR`), single-use D1 wallet auth, and exact `BigInt` satoshi Proof-of-Reserves math.
- **Fennec ID** — Recursive inscription identity cards on Fractal Bitcoin.
- **Edge-Native Bitcoin Stack** — Built with JavaScript/TypeScript, Cloudflare Workers, D1, KV, `@scure/btc-signer`, and `@noble/curves`.

### [Rare Heist](https://warninghejo-blip.github.io/rare-heist/)
Turn-based 1-bit cutaway stealth puzzle game ([repo](https://github.com/warninghejo-blip/rare-heist) · [one-page pitch](https://warninghejo-blip.github.io/rare-heist/pitch/)).

- **Deterministic Stealth & Automated Solver** — 22+ handmade heists with guards, patrol drones, cameras, lasers, and circuits — every level verified by a built-in automated state-space solver.
- **On-Chain Sprites & Player-Evolving Vault** — Loads original 16x16 character frames on-chain (EIP-6963) and runs `Last Heist`, where each winner adds a new obstacle verified in real time for solvability.

## Core Stack

`JavaScript` · `TypeScript` · `Cloudflare Workers / D1 / KV` · `Bitcoin / Fractal Bitcoin (PSBT, BIP-322, BRC-20, Inscriptions)` · `HTML5 Canvas` · `Solidity`

## Links

- Web: [fennecfb.com](https://fennecfb.com)
- Open Source: [fennec-swap](https://github.com/warninghejo-blip/fennec-swap) · [rare-heist](https://github.com/warninghejo-blip/rare-heist)
- X: [@FennecBTC](https://x.com/FennecBTC)
- Playable Demo: [Rare Heist](https://warninghejo-blip.github.io/rare-heist/)
