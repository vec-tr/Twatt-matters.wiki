## **Overview**

This document outlines the Twatt-SOL mapping model, where Twatt tokens represent ownership in a solar energy plant. Twatt tokens are mapped to Solana (SOL), ensuring a transparent and liquid asset structure while factoring in earnings and depreciation.

---

## **🔹 How Twatt Works**

1. **Initial Purchase:** Users buy Twatt tokens representing a portion of the solar energy plant.
2. **SOL Mapping:** When a user purchases Twatt, the platform **buys SOL in real-time at the market price** using exchange APIs and maps it to the user's Twatt holdings.
3. **Storage of SOL:** The purchased SOL is stored in **user-specific custodial wallets managed by the platform**.
4. **Earnings Distribution:** Monthly earnings from the solar plant are added to the user’s Twatt balance.
5. **Depreciation Adjustment:** Twatt value decreases over time based on asset depreciation.
6. **Selling Twatt:** When a user sells Twatt, the **mapped SOL is sold at market price using exchange APIs**, and they receive INR in exchange, which is settled **off-chain** through traditional banking methods.
7. **Exchange-Based Trading:** Instead of maintaining an SOL pool, the platform lists Twatt on exchanges, allowing direct buying and selling of Twatt via the market, automatically adjusting supply.

---

## **🔹 Custodial Wallets & Asset Management**

- Each user has a **custodial wallet managed by the platform** where the purchased SOL is stored.
- Users do not directly manage private keys but can see their SOL balance within the platform.
- The platform **does not maintain a pre-funded SOL pool**—SOL is always bought or sold at the time of Twatt transactions.
- In the future, users may be given the option to **link their non-custodial wallets** (e.g., Phantom, Solflare) to hold their SOL directly.
- Twatt ownership is updated dynamically based on exchange transactions, ensuring seamless entry and exit.

---

## **🔹 Liquidity Management & Considerations**

### **1️⃣ Market-Based SOL Transactions**

- Instead of maintaining a **pre-funded SOL pool**, SOL is **purchased at real-time market prices using exchange APIs** when a user buys Twatt.
- When a user sells Twatt, the **associated SOL is sold at the market rate using exchange APIs**, and INR is transferred off-chain.
- This ensures transparency and avoids liquidity risks from price fluctuations.
- Users transact via the exchange, ensuring automated liquidity balancing.

### **2️⃣ INR Liquidity for Payouts**

- INR payouts occur **off-chain**, meaning the platform needs to ensure sufficient INR reserves in bank accounts.
- Since SOL is sold at market price, INR reserves are replenished immediately when users exit.
- Large SOL-to-INR conversions may still cause **market slippage**, so strategies like batching sell orders should be considered.

### **🔹 How to Ensure Liquidity Stability**

#### ✅ **1. Use Exchange APIs for Real-Time SOL-to-INR Conversions**

- Instead of keeping a pre-funded INR reserve, the platform will **use crypto exchange APIs** (e.g., Binance, WazirX, CoinDCX) to convert SOL to INR instantly.
- This minimizes the need for a separate INR liquidity buffer.
- Real-time INR replenishment happens automatically after SOL sales.

#### ✅ **2. Batch SOL Transactions to Avoid Slippage**

- Instead of buying/selling SOL for every transaction, aggregate multiple buy/sell orders to **reduce market impact**.
- Helps maintain **better pricing efficiency**.

#### ✅ **3. Implement a Cooling-Off Period**

- Allow **instant sales if INR reserves are available**.
- If INR reserves are low, introduce a **24–48 hour withdrawal processing time** to allow for SOL-to-INR conversion without losses.

#### ✅ **4. Dynamic Pricing to Balance Liquidity**

- If too many users are selling Twatt, slightly **reduce buyback price** to discourage panic selling.
- If INR reserves are strong, offer **a small bonus for selling Twatt**, encouraging more liquidity.

#### ✅ **5. Optional USDT/USDC Payouts**

- Instead of INR, offer users an option to **receive stablecoins (USDT/USDC)**, reducing reliance on INR liquidity.
- This also allows users to hold earnings in crypto without immediate conversion.

#### ✅ **6. Exchange-Based Model for Price Discovery**

- Listing Twatt on **crypto exchanges** allows users to buy and sell at **market prices**, reducing dependency on platform-controlled liquidity.
- Ensures that Twatt can be traded independently without impacting the platform's INR reserves.

---

## **🔹 Crypto Exchange API Integration for Real-Time SOL Purchase**

To facilitate seamless INR-to-SOL transactions, the platform will integrate with **crypto exchange APIs** such as:

- **Binance, WazirX, CoinDCX** (for real-time SOL purchase at market price).
- **Fiat On-Ramp Services (Transak, MoonPay)** as an alternative INR deposit method.
- **Custodial Wallet Providers (Fireblocks, BitGo)** for secure SOL storage.

The platform will not maintain an SOL pool but instead rely on **real-time market transactions** for Twatt purchases and sales. This approach ensures:
✅ **Transparent SOL price mapping** without liquidity risks.
✅ **Automated exchange-based transactions** with no manual intervention.
✅ **Secure storage in custodial wallets**, avoiding pre-funded asset pools.

---

## **🔹 Final Verdict: Do You Need to Worry About Liquidity?**

**Yes**, but the **market-based approach eliminates the need for a pre-funded SOL pool**, reducing risk.
✅ SOL is **bought at market rates** instead of being allocated from a fixed pool.
✅ Twatt supply is updated automatically, reflecting the changing ownership structure.
✅ INR **is still the main liquidity concern**, requiring careful reserve management.
✅ Exchange-based trading ensures price discovery and independent transactions.

However, careful **INR reserve management** is necessary to ensure smooth payouts and system stability.

