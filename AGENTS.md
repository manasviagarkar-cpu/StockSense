# StockSense: project rules for the coding agent

You are building StockSense, a stock and restocking tool for small Indian retail stores. Build from `STOCKSENSE_MASTER.md`; it overrides all other docs. Checks: `TEST_CHECKLIST.md`.

## Hard rules (never break)
- The whole app is ONE file: `index.html` (CSS in a style tag, JavaScript in a script tag). Plain HTML, CSS, vanilla JavaScript. No React, no frameworks, no build step, no npm packages, no CDN links, no external fonts. Charts are inline SVG.
- Do not create extra components, hooks, utils, services, config or test files. The only other source file in the project is `api/llm.js`, which already exists. Do not edit it unless asked.
- Phases 1 to 3: no network requests at all. Phase 4: only same-origin GET and POST to `/api/llm`.
- No API keys, no environment variables, no secrets in `index.html`. No Google AI SDK.
- No `alert()`, `confirm()` or `prompt()`. Build confirmations into the page.
- Layout is a TOP BAR with tabs. Not a sidebar. No greeting, no user name, no store name.
- Exactly 5 tabs in the finished app: Dashboard, Items, Sales, Forecast, Restock. Build only the tabs named for the current phase. Any other page or feature (billing, customers, udhaar, profit, WhatsApp, discounts, settings) is a failure.
- No emoji, no gradients, no glassmorphism, no purple. Light theme. Background #FAFAF9, white cards, 1px #E5E5E3 borders, 6px radius, one accent #0F766E. Status badges only: red Critical, amber Reorder, green Healthy, blue-grey Overstock, orange Expiring.
- en-IN number format with the rupee symbol, right-aligned numbers, empty states, visible focus rings, tables scroll sideways on small screens.
- All data fake, seeded, stored in a JS array, saved with localStorage inside try/catch, plus a "Reset demo data" button.

## Working style
- Before writing code in a phase, produce a plan and wait for approval. The plan must list what will change in `index.html` and must NOT include new files.
- Extend the existing file. Never rewrite working parts.
- Keep code readable with short comments. Keep calculations in plain named functions.
- After finishing a phase, run the acceptance list for that phase from `STOCKSENSE_MASTER.md` and print the computed values in your reply.
- If something in the spec is ambiguous, state your assumption in one line and continue.
