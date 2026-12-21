# StockSense v2.0: Test Checklist

## A. Core Inventory, Forecast & Restock
- [ ] Pre-seeded catalog loads **22 SKUs** on initial visit.
- [ ] Import `sample_inventory.csv`: 22 rows accepted, 0 errors.
- [ ] Dashboard shows 4 KPI cards (`Total Products`, `Low Stock Alerts`, `Money in Extra Stock`, `Forecast Accuracy`), dual-series chart (7/14/28d pills), `Quick Sales Log`, `Inventory Overview`, `Restocking Suggestions`, and `Expiry & Waste Watch`.
- [ ] `Items` table shows `Avg/day`, `Lead time`, `ROP`, `Days left`, trend, and plain status labels (`Low Stock`, `Order Soon`, `Extra Stock`, `Healthy`) with `Why?` modal explanations.
- [ ] `Forecast & Restock` budget planner guarantees spend `<= budget` and non-decreasing covered risk from Rs 0 to Rs 60,000.
- [ ] `Purchase List` supports editing qty, removing rows, copying grouped supplier list, sharing on WhatsApp, and marking as received.

## B. Live AI, PDF & Photo Scanning
- [ ] Single environment variable: only `GEMINI_API_KEY` is used (`server.ts`, `api/llm.js`, `.env.example`).
- [ ] `GET /api/llm` returns `{ configured: true, provider: "gemini" }` when `GEMINI_API_KEY` is configured and enables the **Live** toggle.
- [ ] Switching to **Live** reveals the quick-action strip (`Upload PDF / Photo`, `Scan with Camera`, `Scan Sales Bill`, `Start Fresh`).
- [ ] Uploading a **supplier invoice PDF** extracts supplier name, date, total, and line items; matched SKUs update stock/cost and new SKUs default to a safe +15% estimated MRP if none is printed on the bill.
- [ ] Uploading a **customer bill PDF or photo** matches catalog SKUs, converts units (e.g. `1 dozen -> 12 pcs`, `500 g -> 0.5 kg`), and logs sales after confirmation.
- [ ] Live AI failures display explicit inline error messages and never substitute fake demo rows.
- [ ] **Recent Bill & PDF Scans** table appears under `Reports` with timestamps, file names, type, supplier, item count, total, and source.

## C. Real-Life Store Workflow & Data Safety
- [ ] **Tap-to-sell** (`-`/`+`), **Conversational logging** (English/Hindi/Marathi), and **Voice input** (where supported) update stock and forecasts immediately.
- [ ] **Close day** on Sales appends today's sold units to daily history, resets today's counters to `0`, recalculates forecasts, and reports how many items' forecasts changed.
- [ ] **Undo last** reverses the most recent sales confirmation cleanly.
- [ ] **Start fresh (clear demo)** clears sample data, persists an empty custom store across page reloads, and shows onboarding actions to scan/upload real invoices or CSVs.
- [ ] **Backup store (JSON)**, **Restore backup (JSON)**, and **Export Sales CSV** preserve and restore items, sales ledger, purchase list, and scan history.
- [ ] **Reset demo data** restores the original 22 seeded SKUs.
- [ ] No `window.alert`, `window.confirm`, or `window.prompt` calls; no API key input fields in the browser; all extracted text rendered safely via `textContent` / `escapeHtml`.
- [ ] Mobile layout (`<800px`) shows bottom navigation bar and horizontally scrollable tables without overflow.

## D. Vercel Deployment
- [ ] Add `GEMINI_API_KEY` in Vercel Project Settings -> Environment Variables (no other env vars needed).
- [ ] Redeploy and verify `GET /api/llm` returns `{"configured":true,"provider":"gemini"}`.
