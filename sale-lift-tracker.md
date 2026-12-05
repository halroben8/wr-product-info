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

---

## Rate of Sale (ROS) — preliminary, from P8+P9 (added Dec 2, 2026)

**The metric (Michael, Dec 2, 2026):** Rate of Sale is the
**average number of bottles a product sells per week**. Every
product carries two figures:

- **ROS off sale** — average bottles/week while NOT on sale.
- **ROS on sale** — average bottles/week while ON sale. A product
  that basically never goes on sale has no on-sale figure — the
  column stays blank; nothing is invented for it.

**Zero-week exclusion:** a week in which the product sold **zero**
bottles is NOT counted in its average at all. Zero almost always
means the product wasn't available / wasn't on the shelf, and
counting it would drag the rate down for a reason that has
nothing to do with demand. (This is stricter than the period
averages in the tables above, which divide by every week — so
where a product had a zero week, its ROS here is higher than
the Off/wk or On/wk figure for the same product above. Example:
Late Autumn Riesling's on-sale ROS is 10.0 over its 3 selling
weeks; the period average of 7.5 counts its dead fourth week.)

**Unavailable freeze:** if a product is marked **Unavailable**
for the store in Grapevine, its ROS calculation is **frozen** —
the weeks while it's unavailable don't enter the average at
all, so a known stock-out can't drag the number down. This is
the same cross-check as rule 7 above, applied to ROS: the
Unavailable marks are the first thing checked when a product's
weeks are assembled.

**Standing update rule:** ROS is **not** a one-off per-period
number. It is **recomputed every time new sales data arrives** —
each weekly pull as well as each period changeover — from all
the data on hand at that moment, with zero-sales weeks excluded
and unavailable weeks frozen out. The figures below are the
preliminary starting point from P8+P9; they will move as P10
weeks land, and that's expected.

All figures are **bottles per week**, never cases, never
percentages. Nothing here changes the app's order
recommendations — same evidence-base rule as the rest of this
file.

### How these preliminary numbers were built — and their limits

- **Table 1 (23 products)** uses the full weekly figures pulled
  Dec 1, 2026: seven weeks, Oct 12 – Nov 29 (P8 = 4 weeks,
  P9 = 3 weeks), so the zero-week exclusion is genuinely applied
  week by week.
- **Table 2 (103 products)** uses the only other weekly data on
  hand: the two saved P9 weeks, Nov 16–22 and Nov 23–29, 2026.
  Each figure rests on 1–2 counted weeks — preliminary in the
  truest sense. (The Nov 9–15 week was only ever pulled for the
  23 flipped products, so Table 2 can't use it.) Both weeks sit
  inside P9, so each Table 2 product has only one figure: the
  one matching its P9 sale status. Its other column fills in
  when a pull catches it in the other state.
- **The Unavailable freeze can't be applied retroactively to
  P8/P9:** no dated Unavailable stretches are on record for that
  window — the Availability log above is what exists. The four
  products in that log are flagged **⚠suspect** in Table 1 as
  possibly already polluted by an unavailable stretch; from P10
  onward the freeze applies as marks are made.
- **⚠held** = the product's sales come from the JTN BR report
  codes, whose match to the Jackson-Triggs Reserve rows is
  still unconfirmed (Michael's open question). Treat those ROS
  figures as provisional.
- JT Grand Reserve Shiraz (Black Friday flash) can't appear:
  its report name isn't in the sales mapping. It sold 1 and 5
  bottles in the two saved weeks — tiny either way. Products
  whose report names aren't in the mapping are invisible here,
  same limit as the lift analysis.

**Coverage:** 126 products have at least one ROS figure;
123 have an off-sale ROS;
20 have both figures so far.

### Table 1 — the 23 flipped products (7 weeks, Oct 12 – Nov 29, 2026)

| Product | ROS off sale | Off-sale weeks counted | ROS on sale | On-sale weeks counted |
|---|---|---|---|---|
| BASK Pinot Noir 750mL | 15.0 | 3 | 20.0 | 4 |
| BASK Reserve Simply White 750mL | 4.7 | 3 | 10.5 | 4 |
| BASK Sauvignon Blanc 3L | 3.2 | 4 | 8.7 | 3 |
| Bù Cabernet Sauvignon 750mL | 13.8 | 4 | 33.0 | 3 |
| Bù Chardonnay 750mL | 16.0 | 4 | 21.0 | 3 |
| Inniskillin Cabernet Franc 750mL ⚠suspect | — | — | 2.0 | 3 |
| Inniskillin Discovery Series P3 750mL | 1.0 | 4 | 4.5 | 2 |
| Inniskillin Late Autumn Riesling 750mL ⚠suspect | 20.3 | 3 | 10.0 | 3 |
| Inniskillin Riesling Pinot Grigio 750mL | 9.8 | 4 | 18.0 | 3 |
| JT PS Cabernet Sauvignon 4L | 7.3 | 3 | 10.2 | 4 |
| JT PS Merlot 1.5L | 6.0 | 3 | 9.0 | 4 |
| JT PS Merlot 4L | 4.5 | 4 | 1.7 | 3 |
| JT PS Pinot Grigio 4L | 12.0 | 3 | 17.8 | 4 |
| JT PS Sauvignon Blanc 4L | 8.0 | 3 | 13.3 | 3 |
| JT Reserve Meritage 750mL ⚠held | 2.7 | 3 | 9.8 | 4 |
| JT Reserve Merlot 750mL ⚠held | 2.5 | 2 | 21.7 | 3 |
| JT Reserve Pinot Grigio 750mL ⚠held | 3.0 | 3 | 10.0 | 4 |
| JT Reserve Sparkling 750mL ⚠held | 8.0 | 4 | 10.0 | 3 |
| Saintly The Good Rosé 750mL | 1.0 | 2 | 6.0 | 4 |
| Sandbanks Reserve French Kiss 750mL ⚠suspect | — | — | 17.7 | 3 |
| Sidney Rosé 750mL | 2.0 | 3 | 5.7 | 3 |
| Vintage Ink Rebel Red 750mL ⚠suspect | 2.0 | 2 | — | — |
| Vintage Ink Wicked White 750mL | 3.7 | 3 | 6.8 | 4 |

Flag notes for Table 1:

- **Inniskillin Late Autumn Riesling ⚠suspect** — in the
  Availability log: it faded 20 → 8 → 2 → 0 across its P8 sale
  weeks. The zero week is excluded, but the fade itself drags
  its on-sale ROS, and it sold *more* off sale than on — read
  both figures as stock-skewed, not demand.
- **Sandbanks Reserve French Kiss ⚠suspect** — no off-sale
  figure: zero in all three P9 weeks (suspected delisted or out
  of stock). Under the freeze rule those weeks wouldn't count
  anyway — which is exactly why there is no number.
- **Inniskillin Cabernet Franc ⚠suspect** — same shape: no
  off-sale figure (zero in all P9 weeks, suspected not on the
  shelf). Its on-sale ROS rests on 3 small weeks (2, 3, 1).
- **Vintage Ink Rebel Red ⚠suspect** — no on-sale figure: zero
  in all four P8 weeks (suspected not stocked during its own
  sale). Its off-sale ROS rests on 2 counted weeks.
- **Saintly The Good Rosé** — off-sale ROS of 1.0 rests on two
  counted weeks of 1 bottle each. Real, but very thin.
- **JT PS Merlot 4L** — on-sale ROS (1.7) sits *below* its
  off-sale ROS (4.5), the same anomaly noted in the lift table.
  Kept as measured; not trusted as a pattern.

### Table 2 — all other products with sales in the saved P9 weeks

From Nov 16–22 and Nov 23–29, 2026 only. "Status" is the
product's sale status in P9, which is the state the counted
weeks belong to.

| Product | ROS (bottles/wk) | Status in P9 | Weeks counted |
|---|---|---|---|
| Sawmill Creek Pinot Grigio 1L | 37.5 | Off sale | 2 |
| BASK Pinot Grigio 750mL | 35.0 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Pinot Grigio 1.5L | 34.5 | Off sale | 2 |
| Growers 1927 Extra Dry 473mL | 25.0 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Pinot Grigio 750mL | 24.0 | Off sale | 2 |
| BASK Rosé Wine Spritz 355mL | 24.0 | Off sale | 2 |
| Growers Raspberry Ginger Zinger 473mL | 20.5 | Off sale | 2 |
| BASK Hard Sparkling Water Green Tea Peach 355mL | 20.0 | Off sale | 2 |
| BASK Crisp Rosé 750mL | 19.0 | Off sale | 2 |
| BASK Sangria Wine Spritz 355mL | 19.0 | Off sale | 2 |
| Sandbanks Pinot Grigio 750mL | 18.0 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Cabernet Sauvignon 750mL | 18.0 | Off sale | 2 |
| Bodacious Smooth Red 750mL | 17.0 | Off sale | 2 |
| BASK Hard Sparkling Water Black Tea Goji & Blackberry 355mL | 16.0 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Cabernet Sauvignon 1.5L | 16.0 | Off sale | 2 |
| BASK White Wine Spritz 355mL | 15.5 | Off sale | 2 |
| Growers Triple Orchard Berry 473mL | 15.5 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Sauvignon Blanc 750mL | 15.5 | Off sale | 2 |
| BASK Sauvignon Blanc 750mL | 15.5 | Off sale | 2 |
| SOLA-NERO White Wine 1.5L | 13.5 | Off sale | 2 |
| Bodacious Smooth Red 1.5L | 13.0 | Off sale | 1 |
| Saintly The Good Sparkling Rosé 200mL | 13.0 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Sauvignon Blanc 1.5L | 12.5 | Off sale | 2 |
| pid 80099107 | 12.5 | Off sale | 2 |
| Bodacious Moscato 750mL | 12.5 | Off sale | 2 |
| BASK Cabernet Sauvignon 750mL | 12.0 | Off sale | 2 |
| Vintage Ink Whisky Barrel Aged Red 750mL | 12.0 | Off sale | 1 |
| The Noble Experiment Cabernet Sauvignon 750mL | 12.0 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Chardonnay 1.5L | 11.5 | Off sale | 2 |
| MXM Watermelon 750mL | 11.5 | Off sale | 2 |
| Sandbanks Baco Noir 750mL | 11.5 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Pinot Grigio Light 750mL | 11.5 | Off sale | 2 |
| Growers Tropical Clementine Pineapple 473mL | 11.0 | Off sale | 2 |
| Bodacious Smooth White 750mL | 11.0 | Off sale | 2 |
| Growers Tropical Clementine Pineapple 2L | 10.5 | Off sale | 2 |
| Bodacious Cabernet Sauvignon 750mL | 10.0 | Off sale | 2 |
| Growers Harvest Stone Fruit 2L | 10.0 | Off sale | 2 |
| SOLA-NERO White Wine 4L | 10.0 | Off sale | 2 |
| Bodacious Peach Fizz 750mL | 9.5 | Off sale | 2 |
| Sandbanks Dunes White 750mL | 9.0 | Off sale | 2 |
| Caleta Sauvignon Blanc 750mL | 9.0 | Off sale | 2 |
| BASK Chardonnay 750mL | 9.0 | Off sale | 2 |
| Sandbanks Dunes Red 750mL | 8.5 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Merlot 750mL | 8.5 | Off sale | 2 |
| BASK Pinot Grigio 3L | 8.0 | Off sale | 2 |
| Maria Christina Red Wine 1.5L | 8.0 | Off sale | 1 |
| Saintly The Good Sparkling 200mL | 8.0 | Off sale | 2 |
| Sandbanks Sauvignon Blanc 750mL | 7.5 | Off sale | 2 |
| Sawmill Creek Sauvignon Blanc 1L | 7.5 | Off sale | 2 |
| pid 80087080 | 7.5 | Off sale | 2 |
| Maria Christina White Wine 1.5L | 7.0 | Off sale | 2 |
| Sandbanks Reserve Baco Noir 750mL | 7.0 | Off sale | 1 |
| Inniskillin Chardonnay 750mL | 7.0 | Off sale | 2 |
| Sandbanks Rosé 750mL | 6.5 | Off sale | 2 |
| MXM Lemonade 750mL | 6.5 | Off sale | 2 |
| Saintly The Good Sauvignon Blanc 750mL | 6.0 | Off sale | 2 |
| Bù Pinot Grigio 750mL | 6.0 | Off sale | 2 |
| Inniskillin Sauvignon Blanc 750mL | 6.0 | Off sale | 2 |
| Sawmill Creek Chardonnay 1L | 5.5 | Off sale | 2 |
| Bodacious Sangria 750mL | 5.5 | Off sale | 2 |
| Saintly The Good Sparkling 750mL | 5.5 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Dry White Vidal 4L | 5.5 | Off sale | 2 |
| Sandbanks Reserve Marquette 750mL | 5.0 | Off sale | 2 |
| Bodacious Smooth White 1.5L | 5.0 | Off sale | 2 |
| Sawmill Creek Riesling 4L | 5.0 | Off sale | 2 |
| SOLA-NERO Red Wine 4L | 5.0 | Off sale | 2 |
| BASK Reserve Simply Red 750mL | 4.5 | Off sale | 2 |
| Bodacious Moscato Rosé 750mL | 4.5 | Off sale | 2 |
| Bù Pinot Noir 750mL | 4.5 | Off sale | 2 |
| Inniskillin Pinot Grigio 750mL | 4.5 | Off sale | 2 |
| BASK Crisp Rosé 3L | 4.0 | Off sale | 2 |
| Inniskillin Discovery Series Gamay Noir 750mL | 4.0 | Off sale | 2 |
| BASK Pinot Noir 3L | 4.0 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Dry White Vidal 1.5L | 4.0 | Off sale | 2 |
| Bodacious Smooth White 4L | 4.0 | Off sale | 1 |
| Sidney Pinot Grigio 750mL | 4.0 | Off sale | 2 |
| KEW Fracette 750mL | 3.5 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Chardonnay 4L | 3.5 | Off sale | 2 |
| Bodacious Smooth Red 4L | 3.5 | Off sale | 2 |
| Svelte White 750mL | 3.0 | Off sale | 2 |
| Vintage Ink Tequila Barrel Aged Sauvignon Blanc 750mL | 3.0 | Off sale | 2 |
| Saintly The Good Sparkling Rosé 750mL | 3.0 | Off sale | 2 |
| Inniskillin Discovery Series Susse Reserve Riesling 750mL | 3.0 | On sale | 2 |
| Jackson-Triggs Proprietors' Selection Rosé 4L | 3.0 | Off sale | 2 |
| pid 80060055 | 2.5 | Off sale | 2 |
| Svelte Rosé 750mL | 2.5 | Off sale | 2 |
| pid 80083791 | 2.5 | Off sale | 2 |
| Sawmill Creek Merlot 1L | 2.5 | Off sale | 2 |
| BASK Lightly Sparkling Rosé 750mL | 2.0 | Off sale | 2 |
| Jackson-Triggs Proprietors' Selection Shiraz 4L | 2.0 | Off sale | 2 |
| BASK Reserve Simply Rosé 750mL | 2.0 | Off sale | 2 |
| Saintly Fracette 750mL | 2.0 | Off sale | 1 |
| Sawmill Creek Pinot Grigio Chardonnay 4L | 2.0 | Off sale | 1 |
| BASK Cabernet Sauvignon 3L | 2.0 | Off sale | 2 |
| Inniskillin Pinot Noir 750mL | 1.5 | Off sale | 2 |
| pid 981332 | 1.5 | Off sale | 2 |
| Sandbanks Countryside White Blend 750mL | 1.5 | Off sale | 2 |
| Vintage Ink Pink Ink 750mL | 1.5 | Off sale | 2 |
| Blake Boulevard Sauvignon Blanc 750mL | 1.0 | Off sale | 1 |
| Sandbanks Sparkling Rosé 750mL | 1.0 | Off sale | 1 |
| Inniskillin Fracette 750mL | 1.0 | Off sale | 1 |
| Inniskillin Vidal Icewine 375mL | 1.0 | Off sale | 1 |
| Inniskillin Rosé 750mL | 1.0 | Off sale | 1 |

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

## Availability log (for the exclusions above)

Source: the head-office "Wine Rack Not Available to Order Report"
emails; the shared record is the Supabase `product_availability`
table (seeded 2026-12-05, kept current by the 48h email watch).
A zero-sales week for a product listed unavailable in that week's
report is not-stocked, not no-demand — exclude it from ROS.

- **Dec 3, 2026 report** (the current list as of Dec 5): 20
  Grapevine products backordered with Back In Stock dates from
  Dec 3 to Jan 8 (two Sola Nero 4Ls), three with no date (TBC):
  JT Reserve Shiraz Cabernet 750, Inniskillin Merlot-Petit Verdot
  750, Sidney Rosé 750. Longest dated: Sandbanks Merlot Cabernet
  750 to Apr 21 (not mapped — no such row in Grapevine's list).
  Six products marked available again the same report (JT PS
  Cabernet Sauvignon 4L, JT PS Merlot 4L, BASK Sangria Spritz 355,
  three Growers 2L ciders).
