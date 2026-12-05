# ShopLedger repository guide

## Project overview

- This is a CommonJS Node.js and Express point of sale, inventory, Khata ledger, and GST invoicing app.
- `server.js` is the entry point. It serves `public/`, mounts routers from `routes/` under `/api`, and serves printable invoices at `/orders/:id/invoice`.
- `config.js` holds the port and shop, tax, inventory, coupon, and admin settings.
- `lib/store.js` reads and writes the whole `data/db.json` file. Treat this file as live application data; do not edit or reset it unless the task explicitly requires it.

## Important calculation paths

- Checkout totals are computed by `lib/pricing.js` (`computeTotals`) using `lib/coupons.js` and `lib/tax.js`.
- The printable invoice is separately recomputed by `lib/invoice.js` (`computeInvoiceFigures`, `render`). `lib/reports.js` compares invoice figures with saved order totals.
- Order lines currently save HSN but not `gstRate`; checkout resolves HSN slabs, while the invoice falls back to the default GST rate when `gstRate` is absent. Preserve this discrepancy as an explicit concern when changing calculations; do not assume the intended tax or discount policy.

## Change guidance

- Follow the existing CommonJS and callback/function style unless the task calls for a broader migration.
- Inspect the relevant route, library module, and its callers before changing behavior.
- Keep validation and calculations on the server; browser previews are not authoritative for saved orders.
- Avoid adding dependencies for small changes.
- The `test` script in `package.json` is a placeholder that exits with an error; do not treat it as a working test suite. Use focused verification appropriate to the change and report what was run.

## Running

- Install declared dependencies with `npm install` when needed.
- Start the app with `npm start`; the default port is 3000 and can be overridden with `PORT`.
