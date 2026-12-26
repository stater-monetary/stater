# STATER (STR) — Complete Protocol & Blockchain Specification

**Version:** 2.1.0 (Final Mathematically Verified Architecture)  
**Organization:** [Stater Monetary](https://github.com/stater-monetary/)  
**Author:** Rana Halder (`rh-devlab`)  
**License:** Apache License 2.0  

---

## 1. System Identity & Monetary Units

* **Protocol Name:** Stater Network
* **Native Currency:** Stater (`STR`)
* **Smallest Divisible Unit:** `1 STR = 100 Obol` (2 decimal places for everyday retail UX; 8+ decimal places internally for micro-fee accounting).
* **Monetary Epoch Cadence ($t$):** **30 Days (1 Monthly Epoch)**. Target valuation ($V_t$) is computed once at the close of every 30-day epoch and remains fixed throughout the subsequent 30-day window to eliminate intraday trading volatility.
* **Genesis Baseline Calibration ($t = 1$, Dec 24, 2026):** Initialized at $V_0 = 1.000000$ and $M_0 = 1.000000$, representing global baseline purchasing power parity for `1 kWh` of physical energy (~$0.175 USD or ~₹14.80 INR global retail/commercial benchmark), yielding $V_1 = 1.000050$.

---

## 2. The Unified Stater Equilibrium Equations (`v2.1`)

To remain independent of any sovereign fiat currency (USD, INR, EUR, JPY) and regional dietary differences while protecting citizens' purchasing power during both peacetime and global crises, the protocol executes the following four deterministic equations on-chain at every epoch boundary $t \in \{1, 2, 3, \dots\}$:

### Equation 1: Fiat-Free & Caloric-Standardized Data Normalization ($E_t$)
Each reporting nation $j \in \{1 \dots N\}$ provides local wholesale energy prices ($P_e$) per `1 kWh` and the local retail price ($P_c$) of **`3,500 kilocalories (kcal)`** of its primary regional staple grain (e.g., rice, wheat, or maize) via cryptographically verified (`zkTLS`) public feeds. Dividing $P_e$ by $P_c$ algebraically cancels local fiat currencies, neutralizes domestic hyperinflation, and establishes a universal biological energy standard:

$$E_t = \frac{\displaystyle\sum_{j=k+1}^{N-k} \left( \frac{P_e(j,t)}{P_c(j,t)} \right)_{\text{sorted}}}{\displaystyle\sum_{j=k+1}^{N-k} \left( \frac{P_e(j,1)}{P_c(j,1)} \right)_{\text{sorted}}} \quad \text{where } k = \lfloor 0.15 \times N \rfloor \text{ to } \lfloor 0.25 \times N \rfloor$$

* **Outlier & Fault Immunity:** Symmetric trimming drops the bottom $k$ and top $k$ extreme observations per epoch, isolating domestic energy subsidies, temporary portal API glitches, and coordinated cartel manipulation.

### Equation 2: Exponential Moving Average ($M_t$)
Dampens transient seasonal fluctuations by retaining $80\%$ historical state memory while smoothly integrating $20\%$ of the newly normalized global energy index:

$$M_t = (0.20 \times E_t) + (0.80 \times M_{t-1})$$

### Equation 3: Relative Equilibrium Deviation ($\Delta_t$)
Measures the proportional drift between the smoothed physical benchmark ($M_t$) and the preceding epoch's valuation ($V_{t-1}$):

$$\Delta_t = \frac{M_t - V_{t-1}}{V_{t-1}}$$

### Equation 4: Target Valuation Update ($V_t$)
Enforces peacetime price stability via bounded parity oscillation while activating a nonlinear purchasing-power shield during severe global supply shocks:

$$V_t = V_{t-1} \times \left[ 1 + \left(0.0002 + 2.5 \cdot |\Delta_t|\right) \cdot \tanh(\Delta_t) + (-1)^{t+1} \cdot 0.00005 \right]$$

* **Peacetime Stability Regime:** When $|\Delta_t|$ is near zero, $(0.0002 + 2.5|\Delta_t|)\tanh(\Delta_t) \approx 0$, keeping $V_t$ anchored by the bounded parity heartbeat $(-1)^{t+1} \cdot 0.00005$ ($\pm 0.005\%$).
* **Crisis Purchasing-Power Regime:** During sustained global supply shocks or wars, $2.5 \cdot |\Delta_t| \cdot \tanh(\Delta_t)$ scales nonlinearly while bounded by $\tanh(\Delta_t) \in (-1, 1)$, smoothly adjusting $V_t$ to preserve real-world purchasing power without abrupt market whiplash.

---

## 3. Mandatory Core Blockchain Architecture

To function as an autonomous, low-volatility, censorship-resistant currency without central banking intermediaries, the blockchain **must** enforce the following seven architectural layers:

### 3.1. Deterministic & Immutable Consensus Layer (No Admin Keys)
* **Consensus Mechanism:** Lightweight Byzantine Fault Tolerant (**BFT**) Proof-of-Stake requiring a $\ge 67\%$ supermajority threshold, with zero inflationary block rewards.
* **Finality:** Deterministic sub-2-second transaction finality (suitable for physical retail and QR payments).
* **No Kill-Switch / No Blacklist:** Core protocol opcodes strictly prohibit `admin`, `owner`, `pause`, or `freeze` functions. Once deployed, no entity can arbitrarily block an address or reverse settled transactions.
* **Deterministic Fixed-Point Arithmetic:** All on-chain equilibrium math executes using `128-bit` scaled integer arithmetic to guarantee zero floating-point divergence across heterogeneous node hardware.

### 3.2. Intra-Epoch Supply Engine (`Mint` & `Burn`)
Within each 30-day epoch, automated on-chain liquidity mechanisms maintain market parity at $V_t$:
* **Expansion (`Mint`):** If buying demand pushes market `STR` above $V_t$, the protocol mints new `STR` into the liquidity buffer to absorb demand and restore parity.
* **Contraction (`Burn`):** If selling pressure pushes market `STR` below $V_t$, the protocol uses reserve yields and commercial transaction fees to buy back and permanently destroy (`Burn`) `STR`, reducing circulating supply.

### 3.3. Decentralized Multi-Asset Reserve Vault
* **Zero Fiat Bank Dependency:** The protocol holds zero INR, USD, or bank-custodied assets.
* **Autonomous Collateral:** Backing is maintained entirely on-chain using a diversified, non-custodial basket of sovereign crypto assets (e.g., native staked assets, decentralized BTC/ETH representations) locked in immutable smart vaults.
* **Minimum Reserve Ratio:** Enforces a strict on-chain collateralization floor ($\ge 120\%$ reserve ratio) verifiable in real time via cryptographic proofs.
* **Genesis Liquidity Bootstrap Mechanism:** At Mainnet Genesis, `STR` enters circulation strictly through **Permissionless Collateralized Minting**—meaning zero unbacked `STR` is freely distributed. Users or liquidity providers lock at least `120%` worth of supported sovereign crypto collateral into the immutable smart vault to mint the initial circulating `STR` out of the `100,000,000 STR` genesis reserve allocation, guaranteeing `≥120%` backing from the very first block.

### 3.4. Anti-Speculation, Anti-Spam & Manipulation Guardrails
* **Dynamic Velocity Tax (Anti-Flipping Fee):** Holding and spending `STR` normally incurs near-zero fees, but buying and selling large amounts within 24 hours triggers a progressive friction fee (`1.00%` to `5.00%`), making day-trading speculation unprofitable.
* **Anti-Spam Client Micro-PoW:** Because micro-retail transactions (`<100 STR`) carry `0%` monetary fees, each zero-fee transaction requires a lightweight client-side cryptographic puzzle (~0.2 seconds on mobile hardware) to prevent network flood/DDoS spam attacks without mining energy waste.
* **Circuit Breakers:** If total network sell volume exceeds a defined threshold within a single hour, the protocol throttles large institutional outflows while leaving small retail transactions unaffected.
* **Idle Hoarding Demurrage:** Ultra-large dormant wallets (`>1,000,000 STR` inactive for `>365 days`) incur a `0.50%` annual circulation fee routed to validator infrastructure to encourage real economic usage.

### 3.5. Privacy-Preserving Compliance & Tax Guardrails
* **Tiered Velocity Limits:** Unverified wallets can freely transact up to a daily micro-retail limit (`5,000 STR/day`) with zero friction. Crossing institutional thresholds requires a **Zero-Knowledge Compliance Proof (`zk-Proof`)**.
* **Zero-Knowledge Proofs (`zk-KYC`):** Users prove cryptographically that they are not on international sanctions lists without exposing personal identity on the public ledger.
* **Client-Side FIFO Tax Ledger:** Official wallet clients maintain a local, tamper-evident **First-In-First-Out (`FIFO`)** transaction log, enabling one-click tax report exports (`CSV`/`PDF`) for national tax compliance (e.g., Schedule VDA in India).

### 3.6. Human-Centric Wallet & Offline Layer
* **Human-Readable Aliases:** Cryptographic hashes (`0x...`) are abstracted behind human-friendly handles (`@username`).
* **Zero-Fee Retail Micro-Transactions:** Transfers under `100 STR` carry **0% user fee** (subsidized by the commercial velocity fee pool).
* **Light Client & Offline Cryptographic Vouchers:** Mobile wallets operate as lightweight state-proof clients (`<1 MB` footprint) and support signed, time-bound offline payment payloads (via NFC/Bluetooth/QR) that settle on-chain once either device reconnects to the internet.

### 3.7. Decentralized Protocol Upgrades (`SIP`)
Because no admin keys exist, bug fixes and protocol upgrades occur strictly through open **Stater Improvement Proposals (`SIP`)**, public testnet verification, and voluntary software upgrades adopted by **$\ge 80\%$ of independent validator nodes**.

---

## 4. Supply & Tokenomics Summary

| Parameter | Specification |
| :--- | :--- |
| **Total Max Supply** | **Uncapped (Elastic)** — expands and contracts strictly with real economic demand. |
| **Genesis Supply** | **100,000,000 STR** (allocated transparently to the initial Decentralized Reserve Vault and public liquidity bootstrap—zero founder pre-mine lockups). |
| **Mining / PoW** | **None (0%)** — Zero energy-intensive mining exists (only 0.2s client-side anti-spam hash on free micro-tx). |
| **Retail Fee (<100 STR)** | **0.00 STR** (Fee-free everyday commerce). |
| **Standard Commercial Fee** | **0.10%** (Routed 50% to Validator Infrastructure, 50% to Reserve Burn). |
| **Short-Term Flipping Fee** | **1.00% – 5.00%** (Triggered on rapid buy-sell arbitrage within 24 hours). |

---

## 5. What Must Be Excluded (Strict Prohibitions)

1. **No Central Minting Keys:** No human or foundation can manually mint `STR` outside the automated equilibrium equation.
2. **No Custodial Fiat Pegs:** No reliance on private companies holding bank accounts (unlike USDT/USDC).
3. **No Marketing Token Allocations:** No venture capital (VC) pre-sales, paid influencer allocations, or speculative ICOs.
4. **No Plaintext Identity Storage On-Chain:** Personal user data (Aadhaar, PAN, Passport, IP addresses) must never be written to the blockchain state.

---

## 6. Known Engineering Trade-Offs & Limitations (Honest Assessment)

* **Bootstrap Liquidity Sensitivity:** Until the Decentralized Reserve Vault reaches deep liquidity, early-stage market parity remains sensitive to large external liquidity shocks.
* **Oracle Feed Integrity:** Because $E_t$ relies on external energy and `3,500 kcal` staple data, `zkTLS` oracle verification and multi-source redundancy are critical security priorities.
* **Inertial Hysteresis:** Because $M_t$ retains $80\%$ historical weight per epoch, rapid global shocks are absorbed smoothly over multiple months rather than instantaneously—prioritizing stability over immediate repricing.
* **Regulatory Classification:** National tax authorities may classify `STR` as a virtual digital asset (e.g., India's VDA framework), requiring users to declare capital gains (if any) via the wallet's built-in FIFO tax exporter.

---
*This document serves as the complete v2.1 architectural baseline for [stater-monetary/stater](https://github.com/stater-monetary/stater/).*

