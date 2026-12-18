# 02 · Money without floats

*December 2026*

Open any browser console and type:

```js
0.1 + 0.2
// 0.30000000000000004
```

That tiny error is harmless in a game. In a till that sells thousands of items a day, adds 14% VAT and splits bills, it turns into receipts that don't add up and a VAT return that is off by a few piasters. Tax authorities and accountants notice.

## The rule

**Every amount is an integer number of piasters.** 12.50 EGP is stored and computed as `1250`. In Postgres it is a `bigint`; in TypeScript it is a whole `number`, and every money function rejects anything that isn't a safe integer.

Quantities follow the same idea: thousandths. 1.25 kg of cheese is `1250`.

## Where the hard parts are

**Rounding.** Integer division still needs a rounding rule. We round half away from zero, with integer arithmetic only, so `25 / 2` is `13` on every device.

**VAT-inclusive prices.** In Egyptian shops the shelf price usually includes VAT. To find the tax inside a price of 114.00 at 14%:

```
net = round(11400 × 10000 / (10000 + 1400)) = 10000
tax = 11400 − 10000 = 1400
```

The tax is the *difference*, never computed separately, so net + tax always equals the price on the shelf.

**Discounts on a whole order.** A 10 EGP discount on three items must be spread over the lines (for tax and for returns). Dividing 1000 piasters by three gives 333.33. We use the *largest remainder* method: give everyone the floor, then hand out the leftover piasters one by one to the lines with the biggest remainders. 1000 becomes 334 + 333 + 333. Nothing is lost. The same function splits a restaurant bill between friends.

## Tested like it matters

The rules live in one package with no I/O, and every case has a test: inclusive and exclusive VAT, weighed items, order discounts across mixed tax rates, service charge, splitting, change due. One test exists only to prove that `0.10 + 0.20` equals `0.30`. Every future bug gets a test before it gets a fix.

**Lesson:** decide how money works on day one. Changing it after the first real receipt is printed is far harder.
