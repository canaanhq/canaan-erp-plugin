---
name: end-of-day
description: Sum up a day in the business from Canaan. Use when the person asks how today or yesterday went, wants a daily summary, or is closing the shop.
---

# End of day

Give the owner the day on one screen, from Canaan's records.

1. Call `about_company` for today's date and the branches. Use the day the person named, otherwise today.
2. Then read, all at once:
   - `sales_report` for that day. When there is more than one branch, also split by branch.
   - `money_received_or_paid` for that day, received and paid.
   - `cash_and_bank_balances`.
   - `list_cheques` that are due up to three days ahead, received and written.
   - `low_stock`.
   - `list_documents` in the draft state, for invoices and for bills.
3. If a tool refuses because of the person's role, leave that part out and say so in one line.

Answer in the language of the question, in this order, and leave out a part with nothing in it:

- Net sales and the number of invoices, next to the day before.
- Money in and money out, then what is in the cash boxes and the banks now.
- Cheques due in the next three days, with the name, the amount and the date.
- Items about to run out, the five most urgent.
- Drafts waiting to be issued, with their links.

End with the one thing that most needs doing tomorrow, and why. Use the totals the tools give and never add different currencies together. On a day without sales, say so instead of showing zeros.
