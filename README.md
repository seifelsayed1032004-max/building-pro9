# Building Pro9

Notes from building Pro9's business apps in Cairo: what we decided, why, and what we learned on the way.

Pro9 (est. 2023) started as a remote store-monitoring company. We now build our own software:

- **P Assistant** for shops, supermarkets, cafés and restaurants: till (online and offline), stock, accounts, cameras, an owner app and a store website.
- **P Assistant Business** for companies and warehouses: ERP, HR and payroll, budgets and Egyptian tax.
- **P Secur9** for cameras on the shop PC.

The product code is private. These write-ups are public.

## Write-ups

| # | Title | Topic |
|---|---|---|
| 01 | [One map before any code](write-ups/01-one-map-before-any-code.md) | Architecture: a modular monolith split into "bookshelves" |
| 02 | [Money without floats](write-ups/02-money-without-floats.md) | Why every amount is an integer number of piasters |
| 03 | [Let the database say no](write-ups/03-let-the-database-say-no.md) | Permissions with Postgres Row Level Security, and how we test them |
| 04 | [A till that keeps selling when the internet drops](write-ups/04-a-till-that-keeps-selling.md) | Offline-first till, the outbox, and testing a full shift |

New write-ups are added as each part of the build ships.

— Seif Elsayed, founder of Pro9
