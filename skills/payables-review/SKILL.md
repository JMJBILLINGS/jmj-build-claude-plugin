---
name: payables-review
description: Use when the person wants to go through what the company owes vendors, or which bills are due soon.
---

# Payables review

1. Call `payables_report`. It lists approved bills with something left to pay. Bills still in draft or not approved yet are not in it, so say that. If payables are turned off for the company, the tool says so.
2. Group the bills: late, due this week, later. Use the totals the report gives, and add up only what is shown.
3. Point out what needs a look: the oldest late bills, two bills from one vendor with the same amount or the same invoice number, and credits, which lower what is owed.
4. To compare a bill with what was ordered, call `list_purchase_orders` with the vendor, the job and `status: "all"`, and leave out void orders. The report does not say which order a bill is for, so say it is your match and let the person confirm it.
5. If `bills_left_out_of_totals` is more than 0, say how many. Amounts from QuickBooks are not shown here, so those bills have no balance in the answer and may be paid already. JMJ Build has the full figure.

These tools cannot pay a bill or mark one paid. The person does that in JMJ Build.
