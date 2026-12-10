# excel-expenses-vs-budget
# Household & Stall Expense Tracker (Excel 2021)

> **Practice project on synthetic data.** The household, the stall, and every number are fictional and made up for learning. This is not client work. I built it while following a self-study Excel course with step-by-step guidance.

![Dashboard preview](images/dashboard.png)

## 1. The problem
A fictional household that also runs a small stall wanted to know where its money goes each month, whether it stays within budget, and which months or categories cause problems.

## 2. What I built
An Excel workbook with:
- **Expenses table:** 260 lines over 12 months (Nov 2025 – Oct 2026), with drop-down lists for categories and payment methods
- **Budget vs actual by category:** budget, actual, variance, percent used, and status
- **Month-by-category grid** built with SUMIFS
- **Receipt flag** and conditional formatting that highlights cells over budget
- **Checks sheet:** 12 tests, all showing OK
- **One-page dashboard:** four headline numbers and two charts, exported to PDF

## 3. What I found
| Measure | Result |
|---|---|
| Total spent | GH₵ 37,053.53 |
| Total budget | GH₵ 40,560.00 |
| Under budget by | GH₵ 3,506.47 |
| Biggest category | Food (33.4% of spending) |
| Category over budget | Rent, by GH₵ 350.00 (after the April rent rise) |
| Months over monthly budget | 2 (worst: Sep 2026, GH₵ 3,731.32) |

## 4. How I checked it, and the limits
- Every table total was reconciled to total spending by a second method (Checks sheet: all OK).
- **Limits:** one fixed monthly budget per category; no income or savings; synthetic data only.

## Files
| File | What it is |
|---|---|
| `Household_Expense_Tracker.xlsx` | Full workbook |
| `Dashboard.pdf` | One-page dashboard |
| `images/` | Screenshots used in this README |

## Skills shown
Excel tables · data validation · SUM, SUMIF, SUMIFS · IF/AND/OR · COUNTIF · conditional formatting · charts · budget vs actual analysis · data reconciliation · dashboard design
