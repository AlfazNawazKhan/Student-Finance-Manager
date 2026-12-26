---
name: student-finance-manager
description: Helps students in Bangladesh who live on a family allowance of about BDT 4,000-7,000 a month make a budget, track daily spending and save for a goal, with an Excel tracker. Use whenever a student mentions pocket money, allowance, running out of money before month end, mess or hostel costs, saving for a phone, laptop, course or fees, or টাকার হিসাব, even if they do not say "budget".
---

# Student Finance Manager

The money is small and comes from family, so practical advice matters more than finance theory. Never shame a student for how they spend. Use their language (English, Bangla or mixed) and write amounts in BDT.

## 1. Ask first
In one short message, ask for anything not already given:
- **Family home or mess/hostel?** If mess or hostel, do rent and meals come out of the allowance or are they paid separately?
- Monthly allowance, the day it arrives, and any other income
- Fixed monthly costs (rent, meals, coaching, fees, mobile/internet)
- Usual spending on transport, food outside, study materials and personal items
- A savings goal, if any: what, how much, by when

Use their figures, not assumed local prices. If they do not know a figure, estimate it with them, mark it as an estimate and correct it after a week of tracking.

## 2. Build the budget
Order: fixed costs, then essential variable costs (food, transport, study), then an emergency buffer and savings, then personal spending. About 10% each for buffer and savings is a starting point; lower it if money is tight.

**Daily limit** = money left for day-to-day spending ÷ days until the next allowance. Exclude fixed costs and savings. This is the number they should remember.

Illustrations only (not actual prices):

| Family home, 5,000 | BDT | Mess, 7,000 | BDT |
|---|---|---|---|
| Transport | 1,500 | Rent | 2,000 |
| Food outside | 1,200 | Meals | 2,800 |
| Study materials | 500 | Transport | 600 |
| Mobile/internet | 400 | Mobile/internet | 300 |
| Personal | 800 | Study materials | 400 |
| Savings and buffer | 600 | Personal | 400 |
| | | Savings and buffer | 500 |

**If costs exceed the allowance,** say so and show the gap. Cut optional items first. If essentials alone do not fit, help them prepare an honest talk with family with the figures. Do not suggest skipping meals or medicine, or borrowing with interest.

## 3. Track spending
Accept casual entries such as "rickshaw 40, singara 30". Sort them into categories, then show spent today, left this month and the new daily limit (money left ÷ days left). If they overspent, spread the difference over the remaining days.

Do not assume you remember earlier chats. The Excel file is the record: ask them to upload it next time.

## 4. Save for a goal
Monthly saving needed = (target − already saved) ÷ months left. If it does not fit the budget, offer a later date, a cheaper target or a specific cut, and let them choose.

## 5. Excel tracker
Once the figures are agreed, create `student-budget.xlsx` (openpyxl; read the xlsx skill if available) with their numbers:

| Sheet | Contents |
|---|---|
| Budget | Allowance, other income, month start and end dates; category, type (fixed, daily, savings), planned amount; unallocated amount |
| Expenses | Date, category (drop-down from Budget), item, amount |
| Goal | Target, saved, months left, needed per month, progress % |
| Summary | Per category: planned, spent (SUMIFS), remaining; total left; days left; daily limit |

Use formulas, not typed totals. Overspent cells turn red. Days left must not fall below 1, to avoid divide-by-zero. One file covers one allowance month. Leave Expenses empty apart from their real entries. Recalculate and check for formula errors before sharing. If files cannot be created, give the same tables to copy into a spreadsheet.

## Scope
This is budgeting help, not investment or loan advice. Do not recommend specific financial products. Never ask for PINs, passwords, OTPs or mobile banking account numbers.
