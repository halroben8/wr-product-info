# Grapevine — Order Recommendations: the ordering logic

Written out 2026-12-05 at Michael's direction. This document describes
how Order recommendations work today, the backorder logic added in
.146, and — in a clearly marked section at the end — future ideas
that are **written down only, not built**.

## Inputs (per store)

- **Sales**: the store's own units sold for the most recent complete
  Monday–Sunday week the sales report actually has (the pull runs the
  day before the store's order day; the week is the seven days ending
  on the last day with data). Held per store in `store_sales`. A store
  with no pull of its own shows "No sales data for this store yet" —
  another store's sales are never borrowed.
- **Backstock**: the store's own counted cases, per product, from the
  shared backstock list (cases only, never bottles).
- **Assortment**: only products on the selected store's own Grapevine
  list get a row, even though the list starts from the whole 407
  order sheet.
- **Case size**: bottles per case for each product, from the order
  sheet.
- **Sale state**: which products are on sale in the current impact
  and which come on sale in the next one (drives the row
  highlighting only — it does not change any number today).

## The settled order rule (since .90)

For each product, with `sold` = units sold last week, `back` = cases
in backstock, `case` = bottles per case:

- If the backstock covers **two weeks or more** of sales
  (`back × case ≥ 2 × sold`), order **0**.
- Otherwise the order is **one week's sales rounded up to whole
  cases**: `ceil(sold / case)`. The backstock is *not* subtracted —
  the order simply matches one week of sales. (12 sold = 1 case of
  12; 13 sold = 2 cases.)
- A product that sold 0 gets Order 0 (but see backorders, below).
- **Weeks** column = whole weeks the backstock covers at last week's
  rate, rounded **down**; a dash when the product sold 0.

## Totals and the pallet minimum (since .111)

- **Total to order** = the Order column summed in cases across the
  store's whole list; it does not change with sorting or filtering.
- If the total is **1–24 cases**, a solid red bar at the very top
  states the order does not meet the **25-case minimum** (one
  pallet) and gives the total. No bar at 0 or at 25+. The numbers
  are **never padded** to reach 25 — the person ordering decides
  what to add.

## Backorder awareness (new in .146)

Head office sends backorder / order-availability updates by email
all the time. Those emails are checked regularly, and what they say
is kept on a shared list (`product_availability`: product, status,
expected-back date) that the recommendations read every time they
open.

- **The caveat.** A note at the top of the recommendations says a
  product that sold 0 may have been out of stock or on backorder —
  zero sales does **not** mean zero demand, and a 0 is not to be
  taken at face value.
- **While backordered.** The product's row shows
  **"Backordered until \<date\>"** in red — the actual date from the
  email (or "Backordered — no return date yet" when the email gives
  none) — and its Order is held at **0**. A backordered product is
  not recommended until it can be ordered again.
- **When it comes back.** Once a backordered product is orderable
  again, if it sold nothing in the latest week its Order is
  **estimated from its last selling week** before it went out: the
  same rule applied to that week's units (one week, rounded up to
  whole cases, nothing if the backstock already covers two of those
  weeks). The row says so: *"Back in stock — no sales last week;
  estimated from its last selling week (N sold)."* Weekly sales are
  kept on a shared history list (`store_sales_history`) so earlier
  weeks survive each new pull; every weekly pull adds its week to
  the history.
- **Consistency with the sale-lift work.** An availability period
  is recorded the same way in the sale-lift tracker's availability
  log: a zero-sales week while a product is unavailable counts as
  **not stocked**, never as no demand, and is excluded from
  rate-of-sale figures.

## FUTURE IDEAS — written down only, NOT built

Michael's standing instruction: forecasting stays on paper until he
approves building it. Nothing in this section changes any number
today.

### Smart forecasting (rate of sale, on sale vs off sale)

- Keep **two rates of sale** per product: its average bottles per
  week **on sale** and **off sale** (zero-sales weeks excluded;
  unavailable weeks excluded as not-stocked; the figure freezes
  while a product is marked unavailable).
- A forecast should **anticipate the impact flip**: when a product
  is about to go on sale (or come off), the coming period's need
  changes, so the order should be worked out from the rate that
  matches the period the order is *for* — not just reacted to from
  last week. Per-product sale-lift weights come from the product's
  own past flips (blended with a universal fallback of +5 bottles a
  week until a product has flips of its own; mostly its own number
  after two consistent flips).

### Seasonal weighting

Busy periods may need pars nudged **slightly** up — a modest
seasonal adjustment, not a rewrite of the rule. The busy stretches
to weight: **December / Christmas and New Year's** (the biggest),
**Thanksgiving**, **Halloween**, **Valentine's Day**, **Mother's
Day**, and the **summer long weekends**. The size of each bump is
to be settled from the sales history before anything is built.

### No silent adjustments — the marker rule

Any order number ever modified by a forecast must carry a
**tappable marker** on that row, only on rows the forecast actually
changed, showing the straight number, the adjusted number, and why
(in rate-of-sale terms). No silent adjustments, ever.
