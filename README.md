# CoinGecko_Cryptocurrency_Market_Analysis
Interactive Power BI dashboard built directly on live CoinGecko API data (100 coins), covering market cap, supply comparisons, risk tiers, and a price calculator.

# CoinGecko Cryptocurrency Market Analysis (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Source](https://img.shields.io/badge/Data-CoinGecko%20API-8DC63F?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portfolio%20Project-2563EB?style=for-the-badge)

An interactive, multi-page **Power BI** report and market intelligence dashboard built directly on live **CoinGecko API** market data (no static CSV or Excel import), tracking **100 cryptocurrencies** across **7 report pages**.

## Table of Contents

- [Project Overview & Business Problem](#project-overview--business-problem)
- [Executive KPI Snapshot](#executive-kpi-snapshot)
- [Data Ingestion & Power Query Pipeline](#data-ingestion--power-query-pipeline)
- [Data Model & DAX Measures](#data-model--dax-measures)
- [Report Pages & Visual Breakdown](#report-pages--visual-breakdown)
- [Key Analytical Observations](#key-analytical-observations)
- [Repository Structure](#repository-structure)
- [How to Refresh & Run](#how-to-refresh--run)
- [Quality Assurance & Polish Backlog](#quality-assurance--polish-backlog)

## Project Overview & Business Problem

Cryptocurrency markets change rapidly across valuation, liquidity, supply overhang, and intraday volatility. Analysts and retail researchers often struggle to combine headline market breadth (gainers vs. losers), supply-cap outliers, risk tiers, and interactive position sizing in one place.

This project solves that by connecting Power BI directly to the CoinGecko API, shaping the response in Power Query, classifying volatility risk via a custom `RANGE` / `RISK` rule, and pairing market tables with a disconnected quantity parameter for quick price calculations.

## Executive KPI Snapshot

Snapshot from the **Crypto Currency Market Analysis** overview page (earliest `last_updated`: `24-11-2026`):

| Metric | Field / Measure | Value | Interpretation |
| :--- | :--- | :--- | :--- |
| Coins Tracked | `Count of id` | `100` | Top market-cap universe |
| Total Market Cap | `Sum of market_cap` | `2T` | Combined capitalization across tracked assets |
| 24h Market Cap Delta | `24h market cap` | `-98.24bn` | Broad risk-off / market contraction |
| Declining Coins | `Losers` | `83` | 83% of tracked coins negative over 24h |
| Advancing Coins | `Gainers` | `17` | 17% of tracked coins positive over 24h |

## Data Ingestion & Power Query Pipeline

- **Direct API Connection:** Query `CRYPTO` pulls live market records straight from CoinGecko.
- **Applied Steps:** `Source` -> `Converted to Table` -> `Expanded Column1` -> `Changed Type` -> `Added Custom` -> `Changed Type1` -> `Added Conditional Column`.
- **Risk Classification Rule (Power Query M):**

```powerquery
= Table.AddColumn(#"Changed Type1", "RISK", each if [RANGE] > 23 then "HIGH RISK" else if [RANGE] <= 23 then "LOW RISK" else null)
