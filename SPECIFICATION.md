# STATER (STR) — Complete Protocol & Blockchain Specification

**Version:** 0.1.0 (Foundational Architecture)  
**Author:** Rana Halder (`rh-devlab`)  
**License:** Apache License 2.0  

---

## 1. System Identity & Monetary Units

* **Protocol Name:** Stater Network
* **Native Currency:** Stater (`STR`)
* **Smallest Divisible Unit:** `1 STR = 100 Obol` (User-facing decimal precision: 2 decimals for everyday retail; 8 decimals internally for micro-fee accounting).
* **Target Base Purchasing Power:** Calibrated at Genesis to represent the approximate value of an everyday staple item (e.g., ~$0.10–$0.15 USD or ~₹10 INR equivalent in global purchasing power) so retail transactions use simple whole numbers.
* **Monetary Policy Type:** Mining-Free, Uncapped Elastic Supply (`Mint` & `Burn`) governed by an autonomous PID Controller and Decentralized Reserve Vault.

---

## 2. Mandatory Core Components (অত্যাবশ্যকীয় উপাদানসমূহ)

To function as an autonomous, low-volatility, censorship-resistant currency without central banking intermediaries, the blockchain **must** enforce the following six non-negotiable architectural layers:

### 2.1. Deterministic & Immutable Consensus Layer (No Admin Keys)
* **Consensus Mechanism:** Lightweight Byzantine Fault Tolerant (**BFT**) / Proof-of-Stake without inflationary block rewards.
* **Finality:** Deterministic sub-2-second transaction finality (suitable for physical retail and QR payments).
* **No Kill-Switch / No Blacklist:** The core protocol strictly forbids `admin`, `owner`, `pause`, or `freeze` opcodes at the consensus level. Once deployed, no entity can arbitrarily block an address or reverse settled transactions.
* **Permissionless Validation:** Anyone meeting the minimum hardware and stake requirements can run a validator node without institutional approval.

### 2.2. Algorithmic Volatility Dampening Engine (PID Supply Controller)
Instead of hard-pegging to a single fiat currency (like USD) or letting the price swing wildly (like BTC), Stater uses a **Proportional-Integral-Derivative (PID) Controller** to keep daily price drift within a narrow target band (target: **±0.1% to ±0.25% daily maximum drift**):
* **Price Oracle (TWAP):** Decentralized validators aggregate Time-Weighted Average Prices (TWAP) against a basket of global commodities and neutral crypto assets to prevent flash-loan manipulation.
* **Expansion (`Mint`):** If market demand pushes `STR` above the target stability band, the protocol mints new `STR` into the liquidity buffer to absorb demand and bring the price down.
* **Contraction (`Burn`):** If selling pressure pushes `STR` below the target stability band, the protocol uses reserve yields and transaction fees to buy back and permanently burn `STR`, reducing supply and restoring equilibrium.

### 2.3. Decentralized Multi-Asset Reserve Vault
* **Zero Fiat Bank Dependency:** The protocol does not hold INR, USD, or any bank-custodied assets.
* **Autonomous Collateral:** Backing is maintained entirely on-chain using a diversified, non-custodial basket of sovereign crypto assets (e.g., native staked assets, decentralized BTC/ETH representations) locked in immutable smart vaults.
* **Minimum Reserve Ratio:** The protocol enforces a strict on-chain collateralization floor (e.g., ≥120% reserve ratio) verifiable by any user in real time via cryptographic proofs.

### 2.4. Anti-Speculation & Market Manipulation Guardrails
To prevent Stater from becoming a speculative trading casino:
* **Dynamic Velocity Tax (Anti-Flipping Fee):** Holding and spending `STR` normally incurs near-zero fees, but buying and selling large amounts within short windows (e.g., <24 hours) triggers a progressive friction fee (1% to 5%), making day-trading unprofitable.
* **Circuit Breakers:** If total network sell volume exceeds a defined threshold within a single epoch (e.g., 1 hour), the protocol automatically throttles large outflows while keeping small retail transactions unaffected.
* **Idle Hoarding Demurrage (Optional Governance Parameter):** Ultra-large dormant wallets (>1,000,000 STR inactive for >365 days) incur a tiny annual decay (e.g., 0.5%) routed to the network validator pool to encourage real economic circulation over hoarding.

### 2.5. Privacy-Preserving Compliance & Tax Guardrails
To ensure the network does not become a tax haven or money-laundering vehicle:
* **Tiered Velocity Limits:** Unverified wallets can freely transact up to a daily micro-retail limit (e.g., 5,000 STR/day) with zero friction. Crossing institutional/whale thresholds requires a **Zero-Knowledge Compliance Proof (`zk-Proof`)**.
* **Zero-Knowledge Proofs (`zk-KYC`):** Users can prove cryptographically that they are not on international sanctions lists without exposing their name, address, or personal identity on the public ledger.
* **Client-Side FIFO Tax Ledger:** The official wallet client maintains a local, tamper-evident **First-In-First-Out (FIFO)** transaction log, allowing honest citizens to export one-click tax reports (`CSV`/`PDF`) for their national tax authorities (e.g., Schedule VDA in India).

### 2.6. Human-Centric Wallet & Offline Layer
* **Human-Readable Aliases:** Cryptographic hashes (`0x...`) are abstracted behind human-friendly handles (`@username`) mapped locally or via decentralized naming.
* **Zero-Fee Retail Micro-Transactions:** Transfers under `100 STR` carry **0% user fee** (subsidized by the protocol's commercial velocity fee pool).
* **Offline Cryptographic Vouchers:** Supports signed, time-bound offline payment payloads (via NFC/Bluetooth/QR) that settle on-chain once either device reconnects to the internet.

---

## 3. Supply & Tokenomics Summary

| Parameter | Specification |
| :--- | :--- |
| **Total Max Supply** | **Uncapped (Elastic)** — expands and contracts strictly with real economic demand. |
| **Genesis Supply** | **100,000,000 STR** (allocated transparently to the initial Decentralized Reserve Vault and public liquidity bootstrap—zero founder pre-mine lockups). |
| **Mining / PoW** | **None (0%)** — No energy-intensive mining exists. |
| **Retail Fee (<100 STR)** | **0.00 STR** (Fee-free everyday commerce). |
| **Standard Commercial Fee** | **0.10%** (Routed 50% to Validator Infrastructure, 50% to Reserve Burn). |
| **Short-Term Flipping Fee** | **1.00% – 5.00%** (Triggered on rapid buy-sell arbitrage within 24 hours). |

---

## 4. What Must Be Excluded (Strict Prohibitions)

To preserve the integrity of the protocol, the following features are permanently prohibited from the codebase:
1. **No Central Minting Keys:** No human or foundation can manually mint `STR` outside the automated PID algorithm.
2. **No Custodial Fiat Pegs:** No reliance on private companies holding bank accounts (unlike USDT/USDC).
3. **No Marketing Token Allocations:** No venture capital (VC) pre-sales, paid influencer allocations, or speculative ICOs.
4. **No Plaintext Identity Storage On-Chain:** Personal user data (Aadhaar, PAN, Passport, IP addresses) must never be written to the blockchain state.

---

## 5. Known Engineering Trade-Offs & Limitations (Honest Assessment)

* **Bootstrap Liquidity Vulnerability:** Until the Decentralized Reserve Vault reaches deep liquidity, early-stage price stability will remain sensitive to large external shocks.
* **Oracle Dependency:** Because stability relies on external purchasing power data, decentralized oracle security is a critical single point of engineering focus.
* **Regulatory Classification:** Even with low volatility, national tax authorities (such as under India's VDA framework) may still classify `STR` as a virtual digital asset, requiring users to declare capital gains (if any) via the wallet's built-in FIFO tax exporter.

---
*This document serves as the complete architectural baseline for `rh-devlab/stater`.*

