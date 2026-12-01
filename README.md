# Punjab Dairy V12 — billing, payments, entries and dashboard

This is an offline-first Capacitor Android app source release built on the existing V11 project. **Existing local records are not bundled in this ZIP.** No existing IndexedDB keys or database schema names were changed.

## Changes

- Customer/supplier bill names no longer include the phone number in the account box.
- Default summary bills label the current charges `بل`, hide the previous-balance and payment-received rows (the opening/closing balance calculation still includes all recorded prior balances and payments). Only display an additional outstanding line when the admin specifies a nonzero adjustment.
- From/to dates have a dedicated export layout row below the invoice headings. The PDF export splits long statements into multiple pages instead of fitting the whole image on a tiny single page.
- Bills: summary (default), detailed date-by-date monthly or custom-range statement; suppliers also have a paid-receipt mode which requires at least one recorded payment in the selected range.
- Supplier receipts show payments and remaining balance, distinguish full payment from partial payment, and never display Punjab Dairy's bank or Easypaisa collection details.
- Customer bills retain Easypaisa 03239119837 / Ali Abbas and HBL account 13537902119103 / Ali Abbas.
- Payment screen: independent customer and supplier tabs, From/To filters, and All Dates option to see historical payments.
- Entries: per-product unit choice (quantity or PKR) for cow milk, buffalo milk and yogurt. Historical records without a unit retain their prior quantity/rate behavior. Bulk operations skip existing PKR-unit entries to avoid accidental overwriting; edit those individually.
- Dashboard: date-range customer balances and supplier dues, including every account (paginated, not just top five), current-range bills/purchases/payments, and all payments deducted from balances as of the end of the selected range.
- Numeric forms now show 0 as a placeholder rather than an initial editable value.

## Data safety and migration

**Before installing:** Export the complete JSON backup and verify that it is saved outside the phone. Do not uninstall your previous app, clear its storage, or reset app data.

Android in-place updates need the original application ID (`pk.punjabdairy.manager`) and the same signing certificate as the installed APK. Debug builds from new GitHub runners may use different signing keys and fail to install over the existing app. Never choose 'uninstall existing app' when upgrading unless you have already confirmed a usable backup and intentionally accepted the consequences.

The app still uses the `punjab-dairy-data` IndexedDB database (v1). PKR mode adds optional fields to entry objects and does not rewrite old records. JSON import remains an **override** operation, not a merge; use it only when you want to replace the current device database.

## Build the Android APK

Extract the ZIP into your existing repository root, preserving `.github/workflows/build-apk.yml` and the `www` folder. Then run:

```bash
git status
git add .
git commit -m "Punjab Dairy V12 billing and ledger improvements"
git pull --rebase origin main
git push origin main
```

Go to **GitHub > Actions > Build Android APK** to check the run and download its artifact. This release has been JavaScript syntax checked and arithmetic-tested with dummy records; Android APK compilation and native sharing have **not** been verified in this environment.

## Accounting note

Date-range `balance` means balance **as of the end date**: purchases or deliveries recorded up to that day minus payments through that day. The period columns show only entries and payments within the selected date range. Negative balances represent an advance/credit. “Additional outstanding” applies only to the generated invoice and does not change the ledger.
