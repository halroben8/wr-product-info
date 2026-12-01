# Sale-Lift Tracker — Wine Rack Store 358

**What this is:** an ongoing record of how much each product's sales
change when it goes on sale vs off sale, measured at every period
changeover. The goal is a smarter order forecast: instead of guessing,
each product slowly earns its own reliable "sale weight" from its own
track record.

**Owner:** Michael · **Maintained by:** Gary (Muse) · **Store:** 358
(units are BOTTLES, from Power BI Inventory Sold Report)

---

## How to read this file

- **Off/wk** — average bottles sold per week while NOT on sale.
- **On/wk** — average bottles sold per week while ON sale.
- **Extra/wk** — On minus Off. This is the product's *sale weight*:
  how many extra bottles a week to expect when it goes on sale.
- **Flips seen** — how many on↔off changeovers we've measured for
  this product. One flip is a hint. Two or more flips landing near
  the same Extra/wk = the weight is becoming trustworthy.
- A product that sold **zero** while off sale (or on sale) is marked
  **no data** — zero almost always means it wasn't on the shelf, so
  no honest percentage or weight can be worked out for it.

## The rules we're working with (settled Dec 1, 2026)

1. Everything is measured in **bottles per week**, never percentages.
   (A jump from 1 to 3 bottles is "+200%" but really just 2 bottles.)
2. Products on sale in **both** periods being compared are excluded —
   they never flipped, so there's nothing to measure.
3. **Universal fallback:** a product with no track record yet gets
   **+5 bottles/week** when it goes on sale. Tested Dec 1, 2026:
   across all 20 measurable products, the typical gain was ~5
   bottles/week at every size of product, and flat +5 forecast better
   than any percentage rule.
4. **Per-product weight:** once a product has been measured, its own
   Extra/wk is its weight, blended with the +5 fallback (half and
   half after one flip; mostly its own number after 2+ consistent
   flips).
5. Discount size does **not** predict the lift — the product does.
   (BR Merlot was $1 off and gained ~20 bottles/week; the Inniskillin
   Discovery P3 was $3 off and gained ~2.)
6. Nothing here changes the app's order recommendations yet. This
   file is the evidence base; the forecast gets built only when
   Michael says so.
7. **Availability skews everything.** If a product was out of stock
   or not carried for part of a period, its sales for that period
   are NOT demand — they're supply. Any period with a known or
   suspected stock problem gets flagged in the Availability log
   below, the observation is marked **suspect**, and a suspect
   observation does not count toward a product's weight becoming
   "reliable" until a clean flip is measured. Signs of a stock
   problem: zero sales for a full week or more mid-period, or a
   product that stops dead after selling steadily.
   **How a flag gets here:** Michael notes it (in chat, or by
   marking the product Unavailable in Grapevine for that store —
   Gary cross-checks those marks when each observation is written),
   or Gary flags it from the sales pattern itself, marked
   "suspected" until Michael confirms.

---

## Observation 1 — P8 ↔ P9 changeover (measured Dec 1, 2026)

P8: Oct 12 – Nov 8, 2026 (on-sale weeks for the P8 LTOs) ·
P9: Nov 9 – 29, 2026 (on-sale weeks for the P9 LTOs).
Excluded entirely: **JT Reserve Sauvignon Blanc** (on sale in both
P8 and P9 — never flipped).

### Products that went OFF sale in P9 (on in P8)

| Product | Off/wk (P9) | On/wk (P8) | Extra/wk | Flips |
|---|---|---|---|---|
| BASK Pinot Noir 750mL | 15.0 | 20.0 | **+5.0** | 1 |
| BASK Reserve Simply White 750mL | 4.7 | 10.5 | **+5.8** | 1 |
| JT PS Pinot Grigio 4L | 12.0 | 17.8 | **+5.8** | 1 |
| JT PS Merlot 1.5L | 6.0 | 9.0 | **+3.0** | 1 |
| JT PS Cabernet Sauvignon 4L | 7.3 | 10.2 | **+2.9** | 1 |
| JT Reserve Meritage 750mL † | 2.7 | 9.8 | **+7.1** | 1 |
| JT Reserve Pinot Grigio 750mL † | 3.0 | 10.0 | **+7.0** | 1 |
| Saintly The Good Rosé 750mL | 0.7 | 6.0 | **+5.3** | 1 |
| Sidney Rosé 750mL | 2.0 | 4.2 | **+2.2** | 1 |
| Vintage Ink Wicked White 750mL | 3.7 | 6.8 | **+3.1** | 1 |
| Inniskillin Late Autumn Riesling 750mL | 20.3 | 7.5 | **−12.8** ⚠ | 1 |
| Inniskillin Cabernet Franc 750mL | 0 | 1.5 | no data | — |
| Sandbanks Reserve French Kiss 750mL | 0 | 13.3 | no data | — |
| Vintage Ink Rebel Red 750mL | 1.3 | 0 | no data | — |

### Products that went ON sale in P9 (off in P8)

| Product | Off/wk (P8) | On/wk (P9) | Extra/wk | Flips |
|---|---|---|---|---|
| Bù Cabernet Sauvignon 750mL | 13.8 | 33.0 | **+19.2** | 1 |
| Bù Chardonnay 750mL | 16.0 | 21.0 | **+5.0** | 1 |
| BASK Sauvignon Blanc 3L | 3.2 | 8.7 | **+5.4** | 1 |
| Inniskillin Riesling Pinot Grigio 750mL | 9.8 | 18.0 | **+8.2** | 1 |
| Inniskillin Discovery Series P3 750mL | 1.0 | 3.0 | **+2.0** | 1 |
| JT Reserve Merlot 750mL † | 1.2 | 21.7 | **+20.4** | 1 |
| JT Reserve Sparkling 750mL † | 8.0 | 10.0 | **+2.0** | 1 |
| JT PS Merlot 4L | 4.5 | 1.7 | **−2.8** ⚠ | 1 |
| JT PS Sauvignon Blanc 4L | 6.0 | 13.3 | **+7.3** | 1 |

† Sells in Power BI under a Jackson-Triggs "BR" code; the
Reserve↔BR match is still unconfirmed, so treat these weights as
provisional.
⚠ Sold *less* on sale than off — almost certainly a stock problem
(Late Autumn Riesling sold 0 in the last two P8 weeks), not a real
negative lift. Kept on record, not trusted.

**Observation 1 summary:** 20 measurable products. Typical (median)
extra: **+5 bottles/week**. Range −12.8 to +20.4 — wide, which is
exactly why each product needs repeat observations before its own
weight can be relied on.

---

## Availability log (stock problems that skew the numbers)

| Product | Period | What happened | Status |
|---|---|---|---|
| Inniskillin Late Autumn Riesling 750mL | P8 (Oct 12 – Nov 8) | Sold 20, 8, then 2, then 0 across the four P8 weeks — died mid-period while on sale. Its −12.8 "lift" is treated as a stock artifact, not demand. | Suspected — awaiting Michael's confirmation |
| Sandbanks Reserve French Kiss 750mL | P9 (Nov 9 – 29) | Sold 53 bottles in P8, then zero in all three P9 weeks. | Suspected — delisted or out of stock |
| Inniskillin Cabernet Franc 750mL | P9 (Nov 9 – 29) | Zero sales in all three P9 weeks (sold a little in P8). | Suspected — not on shelf |
| Vintage Ink Rebel Red 750mL | P8 (Oct 12 – Nov 8) | Zero sales for the whole P8 period while listed as on sale; only started selling in late P9. | Suspected — not stocked during P8 |

Any new stock-out Michael mentions, or that shows up in the weekly
numbers, gets a row here and the affected observation is marked
suspect in the tables above.

---

## What's next

- **Observation 2 — P9 ↔ P10 changeover:** the Dec 8 and Dec 15,
  2026 sales pulls give the second flip for the P9 and P10 sets
  (17 products went on sale in P10, 10 came off). New rows get added
  here, flip counts go up, and we check which products repeat their
  Observation 1 number.
- Each new changeover adds one observation per flipped product.
  When a product's Extra/wk is consistent across 2+ flips, its
  weight is marked **reliable** in this file.

*Full working and caveats: `sale-lift-analysis-2026-12-01.md` in
Gary's Wine Rack workspace (noise floor ±10–15%/week, October vs
late-November seasonality, stock-outs unknowable for P8).*
