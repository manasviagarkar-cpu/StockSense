# StockSense v2.0

**Plan • Track • Restock.** A simple inventory, sales logging, forecasting, and budget-aware restocking tool built for small Indian kirana shop owners (PS 09: Retail Inventory Intelligence & Demand Forecasting).

It answers three daily questions in plain words: **What is running out? What should I buy? What did I sell?**

## Run it locally
1. Set `GEMINI_API_KEY` (optional — offline mode works with zero keys).
2. Run `npm install && npm run dev`.
3. Open `http://localhost:3000`.

## Deploy on Vercel & Add API Key
1. Push this repo to GitHub and import it in Vercel.
2. Open your Vercel project → **Settings** → **Environment Variables**.
3. Add **one** environment variable:

| Variable | Value |
|---|---|
| `GEMINI_API_KEY` | Your Gemini API key from Google AI Studio |

4. Select **Production** (and Preview/Development if desired), click **Save**, then trigger a **Redeploy** from the **Deployments** tab.
5. Visit `https://your-app.vercel.app/api/llm` — it should return `{"configured":true,"provider":"gemini"}`.

> Without `GEMINI_API_KEY`, the app still works fully using offline formulas and rule parsing (labelled **Offline**).

## Problem Statement (PS 09) Coverage

| Requirement | Feature | Screen |
|---|---|---|
| Ingest 15–25 SKUs with stock, unit cost, daily sales, lead time | 22 seeded items, CSV upload, add/edit item | Inventory |
| Active products, low-stock warnings, capital in extra stock | Top cards | Home |
| Reorder Point = velocity × lead time + safety stock | Exact Level 1 math + "Why?" links | Inventory, Forecast & Restock |
| Dual-series past sales and 7-day forecast chart | Sales vs Demand chart | Home, Forecast & Restock |
| Conversational sales logging that updates stock and forecast | Quick Sales Log (text, tap-to-sell, voice) | Home, Sales |
| Prioritised restock list with exact quantities | Restocking Suggestions | Home, Forecast & Restock |
| Interactive "Forecast & Restock" trigger | Dark green button with recalculation | Home, Forecast & Restock |
| Level 1: moving-average trend that responds to data | Seasonal weekday index + 7-day MA trend | Engine |
| Level 2: LLM parsing into ledger rows and restocking advice | Gemini via `/api/llm` (`GEMINI_API_KEY`) | Sales, Forecast & Restock |
| Signature feature | **Budget-Aware Restocking** | Forecast & Restock |

## Signature Feature: Budget-Aware Restocking
- **What:** A purchase planner that picks the exact whole-pack combination protecting the most sales revenue within your weekly cash budget (Rs 0–60,000, presets 5k / 10k / 15k / 25k).
- **Who:** Small kirana shop owners who have limited cash to spend each week.
- **Why:** A reorder list alone does not tell you what to buy first when money is short. StockSense uses exact knapsack dynamic programming to spend every rupee where it prevents the most stockout losses, and clearly lists **Buy now**, **Buy later**, **Purchase List**, and **WhatsApp sharing**.

## Core Formulas (Level 1)
- `mu` = average of last 28 completed days; `sigma` = standard deviation of the same 28 days.
- `Safety stock = 1.645 × sigma × √leadDays`
- `Reorder point = mu × leadDays + safety stock`
- **Days left** = `stock ÷ mu` ("No recent sales" if `mu = 0`).
- **Extra stock money** = `max(0, stock − mu × 30) × cost`.
- **Forecast:** 7-day deseasonalised moving average with weekday index (min `0.3`) and damped trend, never below `0`.
- **Planning demand (`p`)** = `max(mu, mean of 7-day forecast)`.
- **Suggested qty** (Low Stock / Order Soon): `p × (leadDays + 7) + safety stock − stock`, rounded **up** to `packSize`. Perishables are capped so `stock + order ≤ p × days left` (rounded down to packs).
- **Budget planner:** maximizes `expectedShortage(stock) − expectedShortage(stock + q)` × `sellingPrice` over `T = leadDays + 7` using exact knapsack DP with costs rounded up to whole rupees.

## Limits
- Demo/sample data represents one kirana store in browser `localStorage` (no backend database or multi-store login).
- No festival/holiday calendar effects in the Level 1 forecast.
- Voice input relies on browser Web Speech API support (hidden when unsupported).
- AI text is validated for known item IDs and invented numbers ≥ 10; source is always labelled **AI** or **Offline**.
