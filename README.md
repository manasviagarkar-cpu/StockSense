# StockSense

**From alert to decision.** A stock and restocking tool for small Indian retail stores (kirana shops), built for Vibe-A-Thon 2026 (Problem Statement 09: Retail Inventory Intelligence & Demand Forecasting).

Most small-store apps only alert the owner that an item is low, using a minimum quantity typed in by hand. StockSense goes one step further: it works out when to reorder from sales speed, supplier lead time and demand variability, forecasts the next 7 days, and builds a purchase plan that fits the owner's weekly budget.

> This is a showcase prototype. All data is fake, the login is a front-end demo only, and nothing is sent to a server.

## Features
- Demand-based reorder point and safety stock with a service-level control
- 7-day sales forecast with a confidence band and a visible backtest error
- **Signature feature: Budget-Aware Restocking.** The owner sets a weekly budget and the app ranks purchases by revenue at risk per rupee spent
- Daily decision cards: what to buy, what to discount before expiry, what not to reorder, and which customer dues to collect
- Billing with cash, UPI and udhaar (credit), plus customer balances
- Items, purchases and reports (profit, margin, slow movers)

## Run it
Open `index.html` in a browser. There is no build step and no dependencies.

## Status
- Level 1 (rule-based logic): complete
- Level 2 (LLM-based sales parsing and commentary): planned, stubs are in the code. No API key is used in this version.

## Tech
Plain HTML, CSS and JavaScript in a single file. Data is stored in the browser (localStorage).

## Team
*(your team name and members)*

## Signature feature
**Budget-Aware Restocking**
- **What it is:** a purchase planner that fills a rupee budget in order of revenue protected per rupee spent.
- **Who it helps:** store owners who must decide what to buy with limited cash.
- **Why we built it:** existing apps list low items but don't help decide what to buy first when money is tight.
