# Zurus — Demurrage Currency & Economy Stress-Test Sandbox

A single-file, zero-dependency interactive web simulation (`index.html`) that stress-tests **Zurus** — a custom serialized demurrage currency — inside an adversarial fake stock market and real-economy sandbox. Built with pure HTML, CSS, and vanilla JavaScript for direct local use or GitHub Pages hosting.

**Live Repo:** [https://github.com/Shubham-hahh/Zurus-Simulation](https://github.com/Shubham-hahh/Zurus-Simulation)  
**GitHub Pages:** Deploy the root branch (`main`) and open `/` — no build step or dependencies required.

---

## Core Zurus Mechanics

- **Peg & 50/50 Split:** `1 ZR = $20` face value, split into:
  - **Active Half (`$10` / `0.5 ZR`):** Freely spendable on stocks, goods, or services.
  - **Plan Half (`$10` / `0.5 ZR`):** Tied to a domestic obligation settled strictly in Zurus.
- **Individually Serialized Notes:** Every unit of the `115,205 ZR` initial supply (`$2.30M` face value) carries a unique randomized serial code (e.g., `ZR-8F4A-92C1`), `ownerId`, `status` (`active`, `insured`, `recalled`, `destroyed`), `daysIdle`, monthly rebate tracking, and a 4-hop ownership history.
- **30-Day Monthly Cutoff, Discount & Rebate Pool:**
  - Genuine domestic spending before the 30-day cutoff grants a **1.5% domestic circulation discount** (`$0.30/ZR`) and a **25% rebate on the $10 Plan Half (`$2.50/ZR`)**, paid once per note per month.
  - Rebates are funded **strictly** from a dynamic **GDP Rebate Pool** (`2.2%` transaction tax capture + `2.0%` FX valve exit spread + `100%` of expired/recalled `$2.50` Plan Half penalties). Breakeven velocity is **~5.68×/month**; below that, rebates are rationed rather than printed.
  - Expired, recalled, or destroyed notes past cutoff incur a **25% penalty (`$2.50/ZR`)** on the Plan Half (debited immediately or garnished from future proceeds).
- **Anti-Hoarding Circuit Breaker:**
  - Notes idle past Day 30 trigger a **Hoarding Warning** and a **5-Day Grace Period** (`daysIdle` 31–35).
  - On **Day 6** (`daysIdle >= 36`) without genuine non-wash movement, the bank **recalls** (invalidates) those serial codes and re-issues fresh serials into active circulation to lower-balance active non-whale agents.
- **5.8% Serious-Loan Insurance Shield:**
  - Up to **5.8% of an agent's active serious loans** may be parked as `insured` notes, exempt from hoarding warnings and Day-6 recalls until loans pay down or face recession margin calls.
  - Unbacked shield requests, over-cap deposits, and attempts to hide already-expired notes (`daysIdle > 30`) are blocked.
- **Dollar Trade Valve:**
  - Agents can retire Zurus into USD reserves (permanently marking notes `destroyed`), forfeiting the 1.5% domestic discount, paying a 2.0% FX spread into the Rebate Pool, and paying `$2.50/ZR` on any expired notes. Daily per-agent exit caps throttle bank runs when reserves run low.

## Adversarial Agents & Market (`12 Agents × 12 Months`)

Four fictional stocks (`ACME`, `VORTEX`, `GRID`, `NOVA`) trade peer-to-peer with order-flow price impact alongside a goods/payroll/wholesale loop:

| Archetype | Count | Behavior & Stress Role |
|---|---:|---|
| Everyday Spenders | 3 | Small balances, high velocity purchases & payroll receipt |
| Local Merchants | 2 | Accept Zurus, reinvest into suppliers & pay local wages |
| Day Traders / Arbitrageurs | 3 | Run self-trades, `A→B→C→A` wash rings, duplicate rebate farming & Day 28–30 "Hot Potato" dumps |
| Corporate Borrowers | 2 | Hold `$1.2M` & `$1.5M` active loans; stress-test the 5.8% shield & monthly paydown squeezes |
| Wealthy Hoarders (Whales) | 2 | Start with `50,000 ZR` & `42,000 ZR` (`79.9%` of supply); hoard, try expired-note shields/sibling wash transfers, and hammer the USD exit valve |

## Real-Time Device Clock & Playback Controls

- **IRL Clock Sync (default, instant live start):** Maps all **360 virtual days** directly to **1 real calendar year of device time** (`365` days, or `366` in leap years). On first load, it auto-starts immediately on **Day 1 (`M01 · D001`)** anchored to a shared UTC deployment epoch (`2026-12-22T18:10:00Z`) and deterministic seed so every visitor joins the same live ticking Zurus economy immediately without clicking Start (clicking `Reset` starts a fresh personal run on Day 1).
- **Adjustable IRL Duration:** Switch between presets (`1 Yr`, `180d`, `90d`, `30d`, `7d`, `1d`) or enter any custom value from `0.01` days (`14.4 min` full year, `2.4s / ZR day`) to `3650` days. Extending duration re-anchors the start timestamp so completed virtual days never rewind; shortening catches up seamlessly.
- **Deterministic Reload & Tab-Wake Persistence:** Uses a seeded `Mulberry32` PRNG, a `visibilitychange` wake-up sync, and stores compact clock/seed/shock metadata in `localStorage` (`zurus_sim_clock_v2`), replaying bit-for-bit identically across page reloads without bloating browser storage.
- **Sandbox Playback:** Use `1×`, `5×`, or **`Finish 12 Mo`** anytime to jump out of wall-clock mode and stress-test full runs immediately.
- **Recession Shock & Export:** Stackable **`Trigger Recession Shock`** crashes stocks, cuts export FX inflows, squeezes loan shields, sparks panic dollar exits, and destroys defaulted expired Plan Half obligations. Export summaries as **JSON** or **CSV**.

## Dashboard Features

- **Top KPI Strip:** Month/Day (with mapped calendar date in IRL mode), Total GDP Generated, Money Velocity (vs. breakeven), Active Zurus Supply, GDP Rebate Pool, Total Recalled Notes, and USD Reserves.
- **Live Ledger Integrity Badge:** Verifies exact serialized supply conservation (`active + insured + destroyed === initialSupply`), serial count accounting, and non-negative pool/reserve balances.
- **Vanilla `<canvas>` Charts (no libraries):** Dual-axis `GDP vs. Pool vs. Reserves` (`Monthly` / `Cumul.` toggle with shock markers) and stacked `Agent Net Worth Breakdown` (`Active ZR`, `Insured Shield`, `USD`), both DPR-aware with hover tooltips.
- **Interactive Agent Table & Serial Inspector:** Click any agent row to inspect live `ZR-XXXX-XXXX` serials across active, grace, insured, recalled, and destroyed states.
- **Filterable Event & Exploit Log:** Filter by `All`, `Exploits`, `Recalls`, `FX Valve`, `Shocks`, and `Rebates`.

## Architecture (`index.html`)

All simulation logic lives cleanly inside `<script>` (and is exposed on `window.ZurusSim` for inspection):

- `generateSerial()` — creates unique randomized `ZR-XXXX-XXXX` serial codes
- `tickDay()` — increments idle timers, checks 30-day cutoffs, runs 5-day warnings, Day-6 recalls & recession defaults
- `executeTrade(agent, stock, amount)` — applies 1.5% discount, logs GDP, funds/rations 25% rebates, blocks wash-trade rings & duplicate rebate farming
- `routeToInsurance(agent, amount)` — enforces the `5.8% × activeLoans` shield cap & blocks expired notes
- `exchangeToDollars(agent, amount)` — handles the USD trade valve, exit spread, expired penalties & reserve throttling
- `runAgentBehavior(agent, day)` — rule-based strategies for all 5 agent archetypes

## Quick Start

1. Open `index.html` directly in any modern browser, **or**
2. Enable **GitHub Pages** in repository settings (`Settings → Pages → Deploy from branch → main / (root)`).

## License

Licensed under the [MIT License](LICENSE).
