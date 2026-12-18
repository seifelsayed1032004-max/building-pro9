# 04 · A till that keeps selling when the internet drops

*December 2026*

In Egypt the internet at a shop goes down. Not often, but always at the worst time: a queue at the till on a Thursday evening. A cloud till that stops selling when the line drops is a till the owner will stop trusting.

So the first thing we built for P Assistant was a till that needs **no server at all**.

## The device is the till

Everything the cashier needs lives in the browser's own database (IndexedDB): items, staff, the open shift, every invoice. Scanning, totals, payment, the receipt and the end-of-shift report all work with the cable unplugged.

The tables on the device have the same names and shapes as the tables on the server (`products`, `shifts`, `orders`). When the server is connected, sync is a copy, not a translation.

## The outbox

Every change writes two things **in one transaction**:

1. the change itself (a new invoice), and
2. one row in an `outbox` table: `sales.order_completed` with the invoice inside.

Either both are saved or neither is. There is no moment where a sale exists but the server will never hear about it. When the connection comes back, a worker sends the outbox in order, and the server ignores anything it has already seen, because every row carries an id made on the device.

The header shows it plainly: *"Running on this device · 3 changes waiting to sync"*.

## Same numbers everywhere

The till doesn't do its own arithmetic. Totals, 14% VAT inside shelf prices, weighed cheese at 1.250 kg and change due all come from the same shared package the server uses (see [02 · Money without floats](02-money-without-floats.md)). Supermarket scale labels, the EAN-13 codes starting with `2` that carry the weight, are read by that package too.

## One file

The till builds into a single HTML file of about 870 KB, fonts included. Open it from the desktop and it runs: no installer, no server and no internet.

## Tested like a real shift

An automated test opens that file the way a cashier would and runs a full shift:

- a wrong PIN is refused, then the right one opens the till
- it opens the shift with 500 EGP in the drawer
- it scans three cans and a carton of milk, and an unknown code shows a message
- it adds half a kilo of cheese from the weighing dialog
- it pays 300 and checks that the change is 43.00
- **it reloads the page, as if the power cut out, and checks that the same shift and the next invoice number are still there, with 2 changes waiting to sync**
- it closes the shift with 750 counted against 757 expected, and the Z report says *short 7.00*
- the owner adds a new item and it sells straight away

The test found two real problems before anyone touched the till. An unknown barcode left the search box full, so every item disappeared from the grid. On the payment screen, a column was wider than the screen and pushed the page sideways. Both are fixed, and both checks stay in the test.

**Lesson:** design for the bad day first. Without the internet the till must still sell; the server is where it reports afterwards.
