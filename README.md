# STATER (STR) — Deterministic & Energy-Anchored Monetary Protocol

**Status:** `Phase 1 Complete — Mathematical Model v2.1 Cross-Verified`  
**Organization:** [Stater Monetary](https://github.com/stater-monetary/)  
**Initiated by:** Rana Halder (`rh-devlab`)

**Stater (`STR`)** is an open-source research and engineering initiative developing a borderless, mining-free digital currency protocol designed for everyday human utility and long-term purchasing-power preservation rather than speculative trading.

Named after the ancient Greek **Στατήρ (*Stater*)**—meaning *"standard weight"*—this project replaces centralized banking discretion and volatile crypto speculation with a deterministic mathematical equation anchored to global physical energy (`1 kWh`).

---

## Core Design Principles

1. **Deterministic Neutrality (The Compiler Principle):**  
   Just as a compiler enforces identical syntax and logic rules regardless of who wrote the code, the protocol treats every cryptographic address identically—without `admin`, `owner`, `pause`, or `blacklist` keys.
2. **Physics-Anchored Stability (`1 kWh` & `3,500 kcal` Standard):**  
   Instead of pegging to a single nation's fiat currency, Stater normalizes global wholesale energy (`1 kWh`) against biological staple survival costs (`3,500 kcal` of regional staple grain) using symmetric outlier trimming, algebraically canceling local fiat hyperinflation while keeping monthly drift minimal.
3. **Dual-Regime Purchasing Power Shield (`v2.1`):**  
   During peaceful economic periods, the **Unified Stater Equilibrium Equations** maintain near-zero volatility via bounded hyperbolic tangent damping and parity oscillation (`±0.005%`). During severe global crises or supply shocks, an adaptive nonlinear gain smoothly adjusts `STR` to protect citizens' real purchasing power.
4. **Mining-Free & Anti-Speculation Guardrails:**  
   Zero Proof-of-Work energy waste. Supply expands (`Mint`) and contracts (`Burn`) strictly through mathematical rules, while dynamic short-term velocity fees discourage day-trading speculation and sub-100 `STR` retail transfers carry `0%` user fees (protected by lightweight client-side anti-spam micro-PoW).

---

## Current Roadmap (0% – 100% Engineering Milestones)

This is a patient, iterative engineering project. No mainnet, token sale, or live financial asset exists at this stage.

- [x] **Phase 0 (10%):** Core philosophy (`MANIFESTO.md`), institutional structure (`stater-monetary`), and baseline protocol framing.
- [x] **Phase 1 (25%):** Formulation of the **Unified Stater Equilibrium Equations (`v2.1`)** and 64-bit IEEE-754 cross-model mathematical verification across 4 independent AI engines (Claude, Meta AI, ChatGPT, Google Gemini) spanning 59 cumulative test epochs (`BENCHMARK_REPORT.md`).
- [ ] **Phase 2 (50%):** Deterministic fixed-point (`128-bit` integer) core ledger and lightweight BFT consensus prototype in Rust.
- [ ] **Phase 3 (70%):** Decentralized `zkTLS` energy/caloric oracle feeds, autonomous multi-asset reserve vault (`≥120%` collateral ratio), and `zk-Proof` compliance guardrails.
- [ ] **Phase 4 (85%):** Public testnet deployment, adversarial stress-testing, and open security audits.
- [ ] **Phase 5 (95%):** Human-centric wallet UX (`@username` aliases, offline NFC/Bluetooth vouchers, and one-click local `FIFO` tax export).
- [ ] **Phase 6 (100%):** Mainnet genesis launch and permanent renouncement of developer keys.

---

## Repository Structure

```text
stater/
├── LICENSE               # Apache License 2.0
├── README.md             # Project overview, current status, and verified roadmap
├── MANIFESTO.md          # Core philosophy on compiler neutrality and equal access
├── SPECIFICATION.md      # Complete v2.1 mathematical equations and protocol rules
└── BENCHMARK_REPORT.md   # Multi-model 64-bit mathematical audit & stress-test results
```

---

## Disclaimer

Stater (`STR`) is currently an **experimental software and economic research project**. There is no live coin, no ICO, and no financial solicitation. All specifications are subject to continuous testing and revision.

## License

Licensed under the **Apache License, Version 2.0**. See `LICENSE` for details.
