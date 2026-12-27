# 🛣️ Road Trip Steroid

**Fuel, days and budget split before the first kilometre.**

Built for road trippers, families and van lifers: twelve calculators that answer in seconds, plus a local **Stops & bookings** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Road Trip Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/road-trip-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Stops & bookings board (for example: Lyon overnight / day 2).

## The 12 tools

- **Fuel needed** (L) — fields: Distance (km), Consumption (L/100km)
- **Fuel cost** (€) — fields: Fuel (L), Price (€/L)
- **Driving time** (hours) — fields: Distance (km), Average speed (km/h)
- **Cost per person** (€/person) — fields: Total trip cost (€), People
- **Distance per day** (km/day) — fields: Total distance (km), Driving days
- **Fuel and tolls per km** (€/km) — fields: Fuel cost (€), Tolls (€), Distance (km)
- **Hotel nights cost** (€) — fields: Nights, Price per night (€)
- **Trip CO2** (kg CO2) — fields: Fuel used (L), Factor (kg CO2/L)
- **Rest stops to plan** (stops) — fields: Driving hours, Stop every (hours)
- **Average speed needed** (km/h) — fields: Distance today (km), Hours available
- **Luggage per person** (kg/person) — fields: Total luggage (kg), People
- **Budget remaining** (€) — fields: Budget (€), Spent so far (€)

## Honest limits

- Check road rules, tolls, weather and fatigue guidance for your route — averages hide mountains, traffic and detours.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
