# Nova Finance OS 1.5.038 — 2 Dec 2026

## Fold pays monthly
- Fold now pays once a month: on the 1st, for everything sold through Fold in the previous month. Orders with no statement payout date are counted as paid on the 1st of the following month (e.g. any November order → 1 Dec). Fold refunds come off the same 1st-of-month payout.
- A payout date from a statement still wins.
- Settings → Cash: "Fold payouts" = Monthly: 1st of the next month (default) / After a delay (shows the old delay field). Setting key `foldPayoutMonthly` (missing = monthly).
- Cash breakdown and Pending payouts sheet say "Fold on the 1st of the next month".
- Test fixtures pin `foldPayoutMonthly: false` so older tests keep the delay rule. Tests 48/48 (new test 47).

## Live data
- November statement orders (ids 84, 86–88, 91–95, 97, 102, 111, 116–122, 125, 128): payout_date → 2026-12-01 (were the Shopify deposit-run dates set earlier today). Adjustment tx id 64 (£1.55) dated 2026-12-01.

Upload index.html + sw.js to GitHub Pages.
