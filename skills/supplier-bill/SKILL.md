---
name: supplier-bill
description: Save a supplier's bill in Canaan as a draft from a photo, a PDF or typed lines. Use when the person sends a bill or a purchase invoice and wants it entered.
---

# A supplier's bill

Copy the paper into a draft that the person checks and issues in Canaan.

1. Read the paper: the supplier, the bill's number and date, each line's name, quantity and price, the VAT and the total. Copy the numbers exactly. When one can't be read, ask, and never guess.
2. Find the supplier with `find_customers_or_suppliers`. When more than one fits, ask which. When none fits, ask before adding one with `add_customer_or_supplier`, because it is saved at once.
3. Find each item with `find_items`. Match by code or barcode first, then by name. When you aren't sure, show the choices and ask. Check the unit: a paper that counts cartons isn't counting pieces.
4. Prices in a draft bill are before VAT. When the paper's prices already hold VAT, say how you worked out the price before it.
5. Call `save_draft_bill` with the total and the VAT printed on the paper, so that Canaan can compare them.
6. Give the link to the draft. Say which lines have no item yet and which numbers you weren't sure of.

Only the person issues the bill, in Canaan. When Canaan says the bill is already there, give the link to that one and save nothing. When it says this connection only reads, say where to allow drafts, using the link it gives.
