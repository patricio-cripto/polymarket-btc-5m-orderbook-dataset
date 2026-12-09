# Polymarket BTC 5m Up/Down — L2 Top-5 Order Book Dataset (3,064 Blocks)

High-resolution, second-by-second historical dataset covering **3,064 blocks** of Polymarket BTC 5-minute Up/Down prediction markets. Clean, deduplicated, and structured specifically for algorithmic trading, bot backtesting, and quantitative research.

---

### 📦 Get the Full Dataset (3,064 Blocks | Oct 31 – Dec 4, 2026)

* 👉 **[Buy & Download Full Dataset on Whop ($7 USD) — Card, PayPal & Crypto Accepted](https://whop.com)**
* 🎁 **[Download Free Sample Pack (5 Clean Blocks — $0) on Whop](https://whop.com)**

*(Instant automatic download right after confirmation — delivered in 2 clean ZIP archives).*

---

### 🔍 Dataset Coverage & Cleaning Standards

* **Total Blocks:** `3,064` individual 5-minute market files (`.txt`)
* **Date Range:** October 31, 2026 to December 4, 2026 (`09:20` to `18:30` CLT)
* **Daily Capture Window:** `09:00 – 19:00` CLT (Chile Standard Time / UTC-3)
* **1-Second Deduplicated Grid:** Zero duplicate timestamps (`HH:MM:SS`) and zero look-ahead bias (order book starts at the first real liquidity tick and stops at contract resolution).

---

### 🔍 Free Sample Files Included in This Repository

You can inspect the 5 clean sample files uploaded above (`reporte_unificado_BTC_2026-10-31_09-20.txt` through `09-40.txt`) to verify the exact data structure before purchasing the full 3,064-block archive.

---

### 📊 Dataset Structure (3 Unified Sections per Block)

1. **Section 1 — Market & Spot Price (`UP / DOWN / BTC / DIF_BTC`)**
   Second-by-second implied probabilities (`UP`, `DOWN`), exact BTC spot price, price differential (`DIF_BTC`), and verified block winner.
2. **Section 2 — UP Side Order Book (`L2 Top-5 Depth`)**
   Best Bid, Best Ask, Spread, Midpoint, and Top-5 Bid/Ask liquidity levels (`price:volume`) for the **UP** contract.
3. **Section 3 — DOWN Side Order Book (`L2 Top-5 Depth`)**
   Best Bid, Best Ask, Spread, Midpoint, and Top-5 Bid/Ask liquidity levels (`price:volume`) for the **DOWN** contract.
