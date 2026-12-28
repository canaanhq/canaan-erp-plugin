---
name: late-payments
description: Find which customers are late in paying and prepare the calls. Use when the person asks who owes them, who is late, who to call about money, or wants a payment reminder written.
---

# Late payments

Help the person collect what customers owe, starting with the call that matters most.

1. Call `who_owes_what` for customers. Keep those with a late amount.
2. Put them in order: the oldest debt first, and among debts of a similar age the largest first.
3. For the first five, call `customer_or_supplier_statement` for the last three months. Note the unpaid invoices with their due dates, the last payment, and any cheque that came back.
4. Call `list_cheques` for received cheques. A customer whose cheque is waiting in the safe or at the bank may already have paid, so say it.

Show a short table: the customer, how much is late, how many days the oldest invoice is late, the last payment, and the phone number when Canaan has one. Link each name to its page in Canaan. Below it, say in one line whom to call first and why.

When the person asks for a message to a customer:

- Write it in the customer's language, usually Arabic. Keep it short and polite.
- Name the invoice numbers, the amounts and the due dates exactly as Canaan gives them.
- Give it as text for the person to send. Canaan doesn't send messages, so never say that one was sent.
- Don't threaten, and don't mention other customers.

If nobody is late, say so and name the next invoices to fall due.
