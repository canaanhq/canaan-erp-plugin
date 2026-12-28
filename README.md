# Canaan ERP

Canaan is an accounting, sales and stock system for businesses in Palestine. This plugin connects your assistant to your own company in Canaan, so you can ask about it in Arabic or English and get figures from your books.

You need an account in a company that uses Canaan, and its owner has to turn assistants on in Settings. To get Canaan, write to [hello@canaanhq.app](mailto:hello@canaanhq.app).

## What you can ask

- How much did we sell this month, and how does it compare to last month?
- Who is late in paying us, and who should I call first?
- Which cheques are due this week?
- What is about to run out, and what is about to expire?
- Save this supplier's bill as a draft. (Attach a photo of it.)

## What is inside

| Part | What it does |
| - | - |
| Connection to `https://mcp.canaanhq.app/mcp` | 16 tools that read your company's records and 4 that save |
| Skill `end-of-day` | Sums up the day: sales, money, cheques due, stock running out, drafts waiting |
| Skill `late-payments` | Lists who is late, in the order to call them, with a message you can send |
| Skill `supplier-bill` | Turns a photo or a PDF of a bill into a draft in Canaan |
| Skill `month-review` | Goes through a month: sales, costs, profit and VAT |

The plugin runs no code on your computer. It has no hooks, scripts or packages.

## What it can and can't do

- It sees only what your role in Canaan lets you see.
- It saves invoices, bills and returns only as drafts, and only if you allow drafts when you connect. You check them and issue them in Canaan. A new customer or supplier is saved at once.
- It never issues, pays, receives or deletes anything.

## Connecting

1. Install the plugin and choose to connect Canaan.
2. Sign in to Canaan on its own page and choose the company. Your password goes to Canaan only.
3. Choose whether this connection may save drafts.

A connection lasts 90 days. You can end it at any time in Canaan, under Assistants.

## Your data

When you ask a question, your assistant sends the search it needs to Canaan, such as a month or a customer's name, and Canaan sends back the records that answer it. Your assistant's own provider then handles them under its terms. The plugin sends nothing anywhere else. Read the [privacy policy](https://canaanhq.app/en/privacy) and the [terms](https://canaanhq.app/en/terms).

## Help

The [help page](https://canaanhq.app/en/assistants) has the steps for each assistant. For anything else, write to [hello@canaanhq.app](mailto:hello@canaanhq.app).
