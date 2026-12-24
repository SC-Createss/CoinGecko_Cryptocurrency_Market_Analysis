# CoinGecko Cryptocurrency Market Analysis (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Source](https://img.shields.io/badge/Data-CoinGecko%20API-8DC63F?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portfolio%20Project-2563EB?style=for-the-badge)

An interactive, multi-page **Power BI** report and market intelligence dashboard built directly on live **CoinGecko API** market data (no static CSV or Excel export), tracking **100 cryptocurrencies** across **7 report views** and **2 semantic tables**[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11].

## Table of Contents

- [Project Overview & Business Problem](#project-overview--business-problem)
- [Executive KPI Snapshot](#executive-kpi-snapshot)
- [Dashboard Showcase & Page Walkthrough](#dashboard-showcase--page-walkthrough)
- [Data Ingestion & Power Query Pipeline](#data-ingestion--power-query-pipeline)
- [Data Model, Card Settings & Measures](#data-model-card-settings--measures)
- [Visible Snapshot Rows & Reference Data](#visible-snapshot-rows--reference-data)
- [Key Analytical Observations](#key-analytical-observations)
- [Repository Structure](#repository-structure)
- [How to Refresh & Run](#how-to-refresh--run)
- [Quality Assurance & Polish Backlog](#quality-assurance--polish-backlog)

## Project Overview & Business Problem

Cryptocurrency markets shift continuously across valuation, liquidity, supply overhang, and intraday volatility. Analysts and researchers often struggle to evaluate market breadth (gainers vs. losers), extreme supply outliers, volatility tiers, and interactive position sizing in a single workspace.

This project connects Power BI directly to the CoinGecko API, shapes the payload in Power Query, classifies volatility risk via a custom `RANGE` / `RISK` rule, and pairs market tables with a disconnected quantity parameter (`QUENTITY_INPUT`) for interactive price calculations[cite: 5, 7, 8, 9].

## Executive KPI Snapshot

Snapshot from the **Crypto Currency Market Analysis** overview page (earliest `last_updated`: `24-11-2026`):

| Metric | Field / Measure | Value | Interpretation |
| :--- | :--- | :--- | :--- |
| Coins Tracked | `Count of id` | `100` | Top market-cap universe |
| Total Market Cap | `Sum of market_cap` | `2T` | Combined capitalization across tracked assets |
| 24h Market Cap Delta | `24h market cap` | `-98.24bn` | Broad risk-off / market contraction |
| Declining Coins | `Losers` | `83` | 83% of tracked coins negative over 24h |
| Advancing Coins | `Gainers` | `17` | 17% of tracked coins positive over 24h |

[cite: 7]

## Dashboard Showcase & Page Walkthrough

### 1. Executive Overview — Crypto Currency Market Analysis
Features CoinGecko branding, 6 KPI cards (`Count of id`, `Sum of market_cap`, `24h market cap`, `Losers`, `Gainers`, `Earliest last_updated`), `id` and `name` slicers, a scrollable market table, **Top 5 Suppliers** (`Sum of max_supply`), **Top 5 Coins** (`Sum of market_cap`), and a clustered supply chart[cite: 7].

![Crypto Currency Market Analysis Overview](screenshots/overview.png)[cite: 7, 12]

### 2. Market-Cap Rankings — Crypto Coin Table
Displays rank-ordered assets with brand logos, `market_cap`, `market_cap_change_24h`, and `market_cap_change_percentage_24h` for quick comparison of 24h capitalization shifts.

![Crypto Coin Table](screenshots/coin_table.png)[cite: 1, 12]

### 3. Spot Pricing & Intraday Bounds — Crypto Price Table
Focuses on `market_cap_rank`, `name`, `image`, `current_price`, `high_24h`, `low_24h`, `price_change_24h`, and `price_change_percentage_24h` across leading assets[cite: 2].

![Crypto Price Table](screenshots/price_table.png)[cite: 2, 12]

### 4. Capitalization Leaders — Top 5 by Market Capital
A focused column chart comparing the top five coins by `Sum of market_cap`: Bitcoin (`1.21T`), Ethereum (`0.21T`), Tether (`0.17T`), BNB (`0.07T`), and USDC (`0.07T`)[cite: 3].

![Top 5 by Market Capital](screenshots/top_5_market_cap.png)[cite: 3, 12]

### 5. Tokenomics Scale — Coin: Total, Max, Circulating Supply
Clustered bar chart contrasting `circulating_supply`, `total_supply`, and `max_supply` for high-supply tokens (`HTX DAO`, `Shiba Inu`, `Pepe`, `Rain`, `Pump.fun`)[cite: 4].

![Coin Supply Comparison](screenshots/supply_cpmparison.png)[cite: 4, 12]

### 6. Interactive Sizing — Price Calculator
Combines a searchable/scrollable coin price table (`Aave` through `Bittensor` visible), a `Value` dropdown filter (`All` default), and a `TOTAL_AMOUNT` KPI card (`--` until a selection/input is applied) backed by `QUENTITY_INPUT`[cite: 5, 8].

![Price Calculator](screenshots/price_calculator.png)[cite: 5, 12]

### 7. Volatility Screening — Risk Table
Pairs summary cards (`Max of RANGE`: `3.47K`, `Min of RANGE`: `0.00`, `Average of RANGE`: `39.94`) with a conditional color-coded table (`HIGH RISK` in red tint, `LOW RISK` in green tint, alternating row shading, and a `Total` row)[cite: 6].

![Risk Table](screenshots/risk_table.png)[cite: 6, 12]

## Data Ingestion & Power Query Pipeline

- **Direct API Connection:** Query `CRYPTO` pulls live market records straight from CoinGecko (`https://coin-images.coingecko.com/...` logo URLs included).
- **Applied Steps:** `Source` -> `Converted to Table` -> `Expanded Column1` -> `Changed Type` -> `Added Custom` -> `Changed Type1` -> `Added Conditional Column`[cite: 9].
- **Sample Assets Visible in Query Preview:** `bitcoin` (`btc`), `ethereum` (`eth`), `tether` (`usdt`), `usd-coin` (`usdc`), `binancecoin` (`bnb`), `ripple` (`xrp`), `solana` (`sol`), `figure-heloc` (`figr_heloc`), `tron` (`trx`), `hyperliquid` (`hype`), `zcash` (`zec`), `leo-token` (`leo`), `dogecoin` (`doge`), `usds` (`usds`), `monero` (`xmr`), `chainlink` (`link`), `whitebit` (`wbt`), `ethena-usde` (`usde`), `cardano` (`ada`), `dai` (`dai`), `stellar` (`xlm`), `bitcoin-cash` (`bch`), `litecoin` (`ltc`), `canton-network` (`cc`), `ripple-usd` (`rlusd`), and `tether-gold` (`xaut`)[cite: 9].
- **Risk Classification Rule (Power Query M):**

```powerquery
= Table.AddColumn(#"Changed Type1", "RISK", each if [RANGE] > 23 then "HIGH RISK" else if [RANGE] <= 23 then "LOW RISK" else null)
