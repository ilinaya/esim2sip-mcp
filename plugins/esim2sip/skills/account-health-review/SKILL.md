---
name: account-health-review
description: Produce a short status report of an esim2sip account - lines with problems, minutes used against each company's cap, data left on lines, balance, upcoming charges and unpaid invoices. Use when someone asks for an account review, a weekly or monthly report, what needs attention, how much was used or what was paid. Needs the esim2sip connector.
---

# esim2sip account review

Build one report from several read-only tools. Call only what the question needs: a question about spend does not need the line list.

## 1. What can this user see

Call `get_account` first. It tells you:

- the role and whether access is limited to one company,
- which areas were granted (`access.scopes`) and whether billing is visible (`access.can_view_billing`),
- whether the account is a sandbox (test data, simulated payments).

If an area is not available, leave that section out and say in one line that it was not included and why (not granted, or not available for this role). Do not retry a tool that answered `forbidden_role`.

## 2. Collect

| Section | Tool | Notes |
|---|---|---|
| Problems now | `list_health_issues` | Group by kind. Name at most five lines per kind, then give the count. |
| Minutes | `get_usage` | Current month by default. Flag companies at `warning` or `reached`. Mention refused calls when a hard cap is set. |
| Data left | `get_line` for the lines the user asked about | Only when the user asks about data. Do not loop over every line of a large account: ask which lines or which company. |
| Money | `get_billing_summary` | Balance, next charges, whether the balance covers them, suspension. |
| Unpaid | `list_invoices` with `unpaid_only: true` | Number, period, balance due, due date. Say which are overdue. |
| What was paid | `list_payments` | Only when asked. Give date, amount and purpose. |

For a period other than the current month pass `month` (`YYYY-MM`, up to 12 months back) to `get_usage`.

## 3. Write the report

Order: what needs action today, then usage, then money.

```
Needs attention
- <problem kind>: <count> lines (<names>)
- <company> is at <percent> % of its minutes cap

Usage, <month>
- <minutes> minutes in <calls> calls across <n> companies

Billing
- Balance <amount> <currency>; next charge <amount> on <date> (<covered or not covered>)
- <n> unpaid invoices, <total> due
```

Rules for the report:

- Use the amounts and currency exactly as the tools return them. Do not convert currencies or add tax.
- If remaining data is not reported live (`data.live` is false), say the figure is the allowance, not the live balance.
- State the time of the data ("as of <time>") when the user will forward the report.
- Do not include phone numbers of callers unless the user asked for call detail.
- Offer one next step at the end, for example diagnosing the line with the oldest problem.

## What this connector does not do

It does not buy data, top up the balance, pay invoices, change PBX settings or reissue eSIMs. Those are done in the esim2sip console. If the user asks for one of them, say so and name the console page (Billing, or the line page).
