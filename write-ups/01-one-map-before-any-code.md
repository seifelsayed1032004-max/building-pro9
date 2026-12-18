# 01 · One map before any code

*December 2026*

We are building two products at once: **P Assistant** for shops and restaurants, and **P Assistant Business** for companies. Both need accounting, tax, staff, permissions and an AI assistant. The easy path is to start coding screens. The expensive path, six months later, is two copies of the accounting code that disagree with each other.

So before writing a line, we drew one map.

## The idea: a library with shelves

The system is one codebase and one database, split into **modules**. We call them shelves. Each shelf owns:

- its own tables (in its own Postgres schema: `catalog.products`, `sales.orders`),
- its own business rules,
- its own screens.

Three rules keep the shelves from breaking each other:

1. **A shelf never writes another shelf's tables.** It calls that shelf's public function, or reacts to an event.
2. **Shelves talk through events.** When a sale is completed, `sales` writes one event to an outbox table in the same transaction. Stock, accounting, loyalty and the e-receipt each pick it up on their own. If one of them fails, the sale is still saved and the others still run.
3. **Screens never calculate money, tax or stock.** They call one shared package of pure functions. The offline till and the server run the exact same code, so the numbers can't drift apart.

This is a *modular monolith*: the safety of separate services without running separate services. One deploy, one database, clear walls inside.

## Same structure, two products

The question that shaped everything: does a company need a different database from a café?

No. Both have customers, items, sales, payments, stock, suppliers, staff and books. The difference is depth and which parts are switched on. So every customer account has a `kind` (`store` or `company`) and a list of modules switched on. A café gets tables and a kitchen screen; a company gets projects and payroll runs. The accounting, tax and permission code is written once.

| Shelf | In a café | In a company |
|---|---|---|
| sales | till, shifts, receipts | quotations, sales orders, B2B invoices |
| inventory | stock per branch | several warehouses, batches, expiry |
| accounting | journal, VAT, simple budget | general ledger, cost centres, budget vs actual |
| hr | staff, schedules, attendance | contracts, payroll, social insurance |

## Writing it down

The map lives in the repo as `docs/ARCHITECTURE.md`, next to `AGENTS.md` (rules for every human or AI working on the code). Big decisions get a short record in `docs/decisions/`: what we chose, and what we rejected and why.

That last part matters most. The next person, or the next AI agent, doesn't need to guess why the code looks the way it does.

**Lesson:** a day spent on the map is cheaper than a month spent untangling two products that grew apart.
