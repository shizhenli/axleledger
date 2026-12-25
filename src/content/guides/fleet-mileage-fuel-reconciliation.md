---
title: "Fleet Mileage and Fuel Reconciliation: A Quarter-Close Walkthrough"
seoTitle: "Fleet Mileage & Fuel Reconciliation Guide for Small Fleets | AxleLedger"
description: "A quarter-close walkthrough for small fleets: match odometer logs to fuel card statements, separate personal miles, calculate expected gallons and explain every variance."
keyword: "fleet mileage reconciliation spreadsheet"
targetKeyword: "fleet mileage reconciliation spreadsheet"
publishDate: 2026-12-20
updatedDate: 2026-12-20
draft: false
category: "Fleet Operations"
readingTime: "8 min read"
readMinutes: 8
featuredToolPath: "/tools/quarterly-fuel-reconciler/"
featuredTool: "/tools/quarterly-fuel-reconciler/"
faqs:
  - q: "How often should a small fleet reconcile mileage and fuel?"
    a: "Reconcile every month for a tight fleet and every quarter at minimum. A monthly check catches a shared fuel card or a missed odometer entry while the receipts are still easy to find; the quarter-close then rolls the monthly numbers into a report for the bookkeeper."
  - q: "What if the odometer and fuel card dates do not line up?"
    a: "Pick a cutoff and stay with it. Either include swipes posted inside the quarter and match odometers to the same date, or accrue the boundary fill-up and reverse it next quarter. Mixing a quarter-end odometer with next month's fuel statement creates a variance that is not real."
  - q: "Why does the reconciliation show extra gallons when the card totals look correct?"
    a: "The gallon gap compares fuel bought with the miles the vehicle should have traveled at its baseline MPG. Idling, winter fuel, tire pressure, a heavier load, card sharing or personal trips can all add gallons before the card is wrong. Check the largest receipts and the route before treating the gap as an overcharge."
---

A small fleet rarely loses money in one dramatic transaction. It loses it in small gaps: a fuel card shared between two trucks, a personal trip that never got logged, a quarter-end fill-up that landed in the next statement, or a vehicle whose real MPG has drifted far from the number in the owner's head. By the time the accountant asks why fuel spend is up, the receipts are usually in a shoebox and the odometer readings are in three different group chats.

Mileage and fuel reconciliation fixes that by putting two records on the same line: what the odometer says the vehicle traveled, and what the fuel card says was purchased. The goal is not to accuse a driver. The goal is to explain the quarter, catch a real billing or card problem, and give the bookkeeper a clean set of numbers.

This walkthrough uses a three-vehicle mixed fleet — a van, a pickup and a box truck — and closes one quarter with the same steps you can run in a spreadsheet or in the free [quarterly odometer and fuel reconciler](/axleledger/tools/quarterly-fuel-reconciler/). The arithmetic is simple; the discipline is in the cutoff, the personal miles and the baseline MPG.

## Start with the odometer, not the fuel statement

The odometer is the anchor. For each vehicle, copy the opening reading from the first mileage entry in the quarter and the closing reading from the last entry. Subtract to get total miles. Do not start from the fuel card total; a card statement can include a fill-up for another vehicle, a partial tank or a transaction that posted a day late.

Personal miles come next. A work van that goes home with the driver may carry family errands on the weekend. If those miles are mixed into the business total, the cost per mile looks lower than it is and the fuel variance looks worse than it is. Subtract documented personal or commuting miles from total miles to get business miles. If the amount is material, keep a short log with date, driver and purpose; a sticky note that says “about 30 miles” is not evidence.

For the quarter, Van 01 ran 1,016 total miles with 34 personal miles, leaving 982 business miles. Pickup 02 ran 2,284 total miles with 118 personal miles, leaving 2,166. Box truck 03 ran 3,906 miles with no personal use. Across the fleet, that is 7,206 total miles and 7,054 business miles.

## Match gallons to the miles the vehicles should have used

Next, set a baseline MPG for each vehicle. Use three to five recent fill periods on the same route and season, not the best tank the truck ever produced and not the brochure number. A delivery van on short city stops may average 8.5 MPG; the same van on highway parts runs could see 13. Divide business miles by baseline MPG to get expected gallons.

| Vehicle | Business miles | Baseline MPG | Expected gal | Actual gal | Gallon gap | Fuel card spend | Fuel cost / business mile |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Van 01 | 982 | 8.5 | 115.5 | 118.6 | +3.1 | $418.24 | $0.426 |
| Pickup 02 | 2,166 | 15.2 | 142.5 | 148.2 | +5.7 | $526.12 | $0.243 |
| Box truck 03 | 3,906 | 8.9 | 438.9 | 468.2 | +29.3 | $1,629.34 | $0.417 |
| Fleet total | 7,054 | — | 696.9 | 735.0 | +38.1 | $2,573.70 | $0.365 |

The fleet total hides the story. Pickup 02 is close to its baseline and has the lowest fuel cost per business mile. Box truck 03 carries the largest gallon gap at 29.3 gallons, which is 6.7% over expected. That does not prove a card problem. A box truck that idles at loading docks, pulls a heavier load or runs in cold weather can legitimately burn more fuel. The gap tells you where to look first.

## Work one vehicle all the way through

Van 01 is the cleanest example. The odometer moved from 41,102 to 42,118, a total of 1,016 miles. After removing 34 personal miles, the business total is 982. At the 8.5 MPG baseline, expected gallons are 115.5. The fuel card shows 118.6 gallons, so the gap is 3.1 gallons, or 2.7% over expected.

At a pump price of $3.48 per gallon, those 118.6 gallons should have cost $412.73. The card statement shows $418.24, a card variance of $5.51. That could be a fuel surcharge, a fee, a price difference between the pump and the card statement, or a receipt that belongs to a different vehicle. On its own, $5.51 is not worth an hour of detective work. Alongside a 3.1-gallon gap, it is a note for the quarter-close file.

The fuel cost per business mile is $418.24 divided by 982, or $0.426. That is fuel only. The full operating cost per mile includes maintenance, tires, insurance, depreciation and fees, and it is usually much higher. Keep the two numbers separate so a route quote does not confuse the fuel bill with the cost of owning the truck.

## Reconcile the card spend as a second check

Gallons times pump price tells you what the fuel should have cost. The card statement tells you what was charged. Comparing those two numbers is a different check from the gallon gap. A fleet can have a normal gallon gap and still find a card issue: a fee, a split transaction, a missing receipt or a price that does not match the pump.

Run both checks for every vehicle. If the card variance is large, pull the individual swipes and match them to the dates. If the gallon variance is large but the card variance is small, the fuel was bought at a plausible price — the question is whether the vehicle actually needed it. That usually points to route, load, idling, a shared card or unlogged miles.

Do not average the two checks into one vague “fuel is up” number. The gallon gap and the dollar gap answer different questions, and the fix for one is not necessarily the fix for the other.

## Where small fleets get into trouble

The first mistake is a soft cutoff. If the quarter ends on a Sunday and the card statement includes a Monday fill-up, the odometer and the gallons describe different periods. Pick a date, match both records to it and note any accrual.

The second is a shared fuel card. If two trucks use one card, every swipe belongs to the fleet but not to one vehicle. Split the statement by receipt or telematics before entering gallons; otherwise both vehicles show a false variance.

The third is using a best-case MPG baseline. A truck that once got 12 MPG on a highway trip will look broken at 8.5 MPG in city service. Set the baseline from the work the vehicle actually does.

The fourth is leaving personal miles undocumented. A rough deduction is hard to defend and can hide a real fuel issue. A short log is enough if it is dated and tied to the driver.

The fifth is reconciling once a year. A quarter is long enough to hide a recurring problem and short enough to keep the receipts findable. Monthly is better for a busy fleet, with a formal quarter-close summary for the bookkeeper.

## A repeatable quarter-close checklist

1. Export or collect the opening and closing odometer for every vehicle for the same date range.
2. Subtract documented personal miles and record the business miles per vehicle.
3. Enter the baseline MPG, gallons purchased and fuel card spend for each vehicle.
4. Calculate actual MPG, expected gallons, the gallon gap and the card spend variance.
5. Flag any vehicle more than 7–8% over expected gallons or with a card variance above $10.
6. Pull the largest receipts for flagged vehicles and note a reason or a follow-up.
7. Save the quarter summary with the odometer log and fuel statement so next quarter starts from a clean baseline.

If you are doing this in a spreadsheet you rebuild every quarter, the [AxleLedger Small Fleet Reconciliation Pack](/axleledger/pro-kit/) keeps the odometer log, fuel card match, cost-per-mile model and quarterly variance in one linked workbook. The point is not to replace your bookkeeper; it is to hand over a quarter that already adds up.

## Frequently Asked Questions

### How often should a small fleet reconcile mileage and fuel?

Reconcile monthly when fuel spend is a large share of cost, and at least quarterly for every fleet. Monthly catches a shared card or a missed odometer entry while the receipts are still easy to find. The quarter-close rolls the monthly numbers into one report.

### What if the odometer and fuel card dates do not line up?

Choose a cutoff and apply it to both records. Include swipes posted inside the quarter and match odometers to the same date, or accrue the boundary fill-up and reverse it next quarter. Never mix a quarter-end odometer with next month's statement.

### Why does the reconciliation show extra gallons when the card totals look correct?

A positive gallon gap means the vehicle bought more fuel than its miles imply at the baseline MPG. Idling, weather, tire pressure, load, card sharing or personal miles can cause it before the card is wrong. Check the largest receipts and the route before calling it an overcharge.
