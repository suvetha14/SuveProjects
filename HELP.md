# My Life Manager — Help Guide

A personal finance and lifestyle tracker covering loans, income, expenses, savings, groceries, supplements, skincare, budgets, and reports — all in one place.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Dashboard](#dashboard)
3. [Loans](#loans)
4. [Income](#income)
5. [Expenses](#expenses)
6. [Savings & Investments](#savings--investments)
7. [Grocery](#grocery)
8. [Shopping List](#shopping-list)
9. [Supplements](#supplements)
10. [Skincare & Beauty](#skincare--beauty)
11. [Budget Planner](#budget-planner)
12. [Reports & Analytics](#reports--analytics)
13. [Settings](#settings)
14. [Key Concepts](#key-concepts)

---

## Getting Started

1. Open the app and enter the shared access **password** on the login screen.
2. You're taken straight to the **Dashboard** — no extra profile-selection step.
3. Navigate between sections using the sidebar (desktop) or bottom toolbar (mobile).

Supported currencies: INR, USD, EUR, GBP, AUD, CAD, SGD, AED, JPY. Configure your currency, date format, and timezone under **Settings**.

---

## Dashboard

Your unified overview for the month.

- **Stats:** Monthly income, monthly expenses, total savings, outstanding loan principal, principal/interest repaid, grocery & lifestyle spending.
- **Charts:** Income vs. expense trend (6 months), expense category breakdown, savings growth, loan repayment progress.
- **Reminders:** Upcoming EMIs, expiring groceries, low-stock alerts across grocery/supplements/skincare.
- **Recent Transactions:** Quick feed of the latest activity.
- Use the month/year filter to review past periods.

---

## Loans

Track one or more loans with full EMI schedules.

- **Add a loan:** name, lender, principal, interest rate, interest method (flat or reducing balance), tenure, EMI amount, due day.
- **Loan detail page:** installment-by-installment schedule (upcoming/paid/overdue/skipped), full payment history, and a term-change audit log.
- **Record a payment** against any upcoming/overdue installment, or **skip** one if deferred.
- **Edit a payment** (adjusts principal/interest split) or **delete** it to revert the schedule.
- **Edit Loan:** change EMI, interest rate, remaining tenure, or the outstanding/original principal — every change is logged with before/after values.
- **Prepayment Calculator:** estimate a new closure date from an extra payment.
- **Close Loan** when fully paid off, or **Delete Loan** to remove it (and its schedule/payments/history) entirely.

---

## Income

- **Add / Edit / Delete** income entries (amount, source, date, description, account, recurring flag).
- Sources: Salary, Bonus, Incentive, Freelance, Interest, Other.
- Mark an entry **Recurring** so it's counted consistently in monthly summaries.

---

## Expenses

- **Add / Edit / Delete** expenses (amount, category, date, payment method, account, description, recurring flag).
- 14 default categories: EMI, Groceries, Utilities, Rent, Transportation, Healthcare, Supplements, Skincare, Shopping, Travel, Entertainment, Family, Subscriptions, Miscellaneous (add custom ones in Settings).
- **Note:** only manually-added expenses can be edited or deleted. Expenses auto-generated from loan payments, grocery purchases, supplement/skincare purchases, or shopping-list checkout are read-only here — edit them from their source section instead.

---

## Savings & Investments

- **New Account:** name, type (Savings, Emergency Fund, Fixed Deposit, Recurring Deposit, Mutual Fund, Gold, Other), initial balance, optional target amount/date, optional interest rate.
- **Log a transaction** (contribution, withdrawal, or returns) from each account card.
- A progress bar shows how close you are to your target amount.

---

## Grocery

Inventory management for food and household items.

- **Add an item:** name, category, unit, minimum stock level, notes.
- **Purchase:** log quantity bought, price, store, date — updates stock and last-purchase info.
- **Consume:** log quantity used, which reduces stock.
- **History:** view every purchase/consumption record per item.
- Items below their minimum stock level are flagged **Low Stock** and surfaced on the Dashboard.

---

## Shopping List

A unified, auto-generated list built from low-stock grocery, supplement, and skincare items.

- **Filter** by category (grocery, supplement, skincare, household, personal) or priority (high/medium/low).
- **Select items** (individually or via Select All) and **Proceed to Shopping** to mark them purchased and log the expense automatically.
- **Add a custom item** for anything not auto-suggested; custom items can be edited or deleted.
- Each item shows the quantity needed and an estimated price, with a running estimated total for your selection.

---

## Supplements

- **Add a supplement:** product name, brand, dosage, frequency, quantity, expiry date, price.
- **Log Dose** to record daily consumption (decrements remaining quantity).
- **Refill** to add a new purchased batch.
- A remaining-quantity progress bar flags **Low Stock** (≤20% left) and **Expiring Soon** (≤30 days).

---

## Skincare & Beauty

- **Add a product:** name, brand, category, purchase/expiry date, price, quantity, usage frequency, routine (morning/night/both).
- **Morning & Night Routine cards** let you check off products as you use them, auto-decrementing quantity.
- **Refill** to log a new purchase.
- Products show estimated days remaining, with **Low Stock** (≤10 days left) and **Expiring Soon** (≤30 days) badges.

---

## Budget Planner

- **Set a budget** three ways: by expense category, a total monthly cap across all expenses, or a minimum savings target.
- Each budget card shows allocated vs. spent, % consumed, and remaining amount, color-coded (green → on track, yellow → near limit, red → over budget).

---

## Reports & Analytics

- Switch between **Monthly / Quarterly / Yearly** views and navigate periods.
- See total income, total expenses, net cash flow, principal repaid, interest paid, investment contributions, and supplement/skincare spending.
- Charts: category-wise expenses and budget-vs-actual comparison.
- **Export to CSV**: expenses, income, or loan payments.

---

## Settings

- **Preferences:** currency, date format, timezone.
- **Reminders & Notifications:** toggle and configure "days before" for EMI due, bills, low inventory, grocery/supplement/skincare refills, savings goals, and monthly summary.
- **Accounts:** add/edit/delete payment accounts (bank, cash, wallet, credit card) used across Income/Expenses.
- **Expense Categories:** add custom categories alongside the defaults.

---

## Key Concepts

| Concept | Behavior |
|---|---|
| Recurring transactions | Flag on Income/Expense entries for consistent monthly tracking |
| Low stock alerts | Grocery (≤ min level), Supplements (≤20%), Skincare (≤10 days left) |
| Expiry reminders | Surfaced on the Dashboard for groceries, supplements, and skincare nearing expiry |
| EMI schedule | Auto-calculated from principal/rate/tenure; can be paid or skipped per installment |
| Term changes | Editing a loan's principal, rate, EMI, or tenure is logged with old/new values and recalculates the schedule |
| Source-tracked expenses | Expenses created from loans/grocery/supplements/skincare/shopping are read-only in the Expenses page |
| Budget vs. actual | "Spent" = matching expenses in the period; "Allocated" = the limit you set |
