# Punjab Dairy V13 — invoice columns and settlement accounting

This is an offline-first Android Capacitor source update built from the V12 project. It intentionally **retains the application ID, IndexedDB database name (`punjab-dairy-data`) and stored record format (version 1)**. The new payment fields are optional, so older records and older JSON backups still load.

## Fixed / added

- **Customer PNG and PDF invoice:** shows a milk/yogurt item only if that item was purchased (quantity or PKR amount). Unused buffalo-milk or yogurt rows are suppressed.
- **Detailed customer statement:** separate date, cow milk, buffalo milk, yogurt, total columns. If a product was sold by fixed PKR value rather than quantity, the amount is shown as PKR in the corresponding product column. Total comes from stored rates or PKR amounts, rather than incorrect inferred rates.
- **Headers / export layout:** item and date detail headings are now explicitly drawn into the invoice canvas. PNG and PDF use the same renderer. Canvas height grows with the statement to avoid text running into the footer. PDF still splits tall images into pages; it is not a typeset vector PDF.
- **Customer receipts:** a payment records both the actual payment date and the **billing month cleared** (`coveredMonth`, e.g. `2026-11`). Billing months are visible on the Payments grid; monthly customer summaries apply payments to the selected bill month even when paid later.
- **Supplier payments:** a payment records its actual date and **settlement From/To dates** (`coveredFrom`, `coveredTo`). Those dates are visible in the Payments grid and are matched to the supplier statement's selected range.
- **Supplier payment receipt:** supplier payments and outstanding balances are differentiated. Supplier receipts never include Punjab Dairy HBL/Easypaisa collection instructions.
- **Consistent ledger balances:** net customer receivables and supplier payables use all purchases/deliveries minus all actual recorded payments. Dashboard reports include separate account advances (negative balances) so advances from one customer/supplier cannot hide what another owes.
- **Old records:** an old payment lacking settlement fields is treated as associated with its payment-date month (customer) or payment date (supplier). No historical allocation is guessed.

## Important accounting semantics

The account ledger is cash-date based, while *which bill/period a payment clears* is stored separately. A customer may pay a November bill in December; their overall outstanding balance is reduced immediately when the payment is recorded, and the November bill reflects that payment allocation. A supplier may be paid on Dec 8 for milk purchased Dec 1–7; a statement for Dec 1–7 can include that settlement, while a cash-as-of-Dec-7 balance would still show it unpaid. These are different views, not a duplicate payment.

For supplier payments, a settlement will appear in a bill if its entire settlement range is inside the chosen statement period. For customer bills, month attribution is used. For custom *partial-month* customer date ranges, month-attributed payments may represent the whole month; prefer full-month bills for monthly settlement accounting. Overlapping or split supplier payment allocations are not prorated automatically. This avoids inventing unrecorded amounts.

## Safety before installing

1. **Do not uninstall the current Punjab Dairy application.** Back up the full JSON database and verify the file is saved outside the phone before any app update.
2. Your new APK must use the **same Android app ID and signing certificate** as your installed APK for in-place upgrades to retain data. The source code alone cannot guarantee that.
3. Build the ZIP in the same existing GitHub repository: extract its contents into the repository root, then commit and push. GitHub Actions builds a debug APK when configured. A permanent signing key is recommended for future safe updates.
4. Test a customer using only cow milk, a customer with yogurt paid by PKR, an old payment, a payment clearing a prior month, and a supplier weekly settlement before trusting real invoices.

## Checks

- `node --check www/app.js` passed.
- Automated isolated JavaScript tests passed for quantity-rate and PKR entry totals, monthly payment attribution, supplier settlement attribution, overall balances, conditional product lines, and invoice canvas section headings.
- **Not tested on an Android device.** Local Chromium navigation was blocked by the testing environment, so please check exported images and PDFs on your handset.

## Build

```bash
git add .
git commit -m "Punjab Dairy V13 billing and payment accounting fixes"
git pull --rebase origin main
git push origin main
```

See `.github/workflows/build-apk.yml` for the automated GitHub APK workflow.

## Version 15 – payment allocation and receipt clarity

- Customer and supplier dashboard balances for a selected period now use payments **allocated to that period**, instead of incorrectly filtering only by the actual date money changed hands.
- Example: a payment received on 2 December but marked as clearing November is counted in the November dashboard and invoice.
- A period balance is calculated as **delivery or purchase charges in the period minus payments allocated to that period**. It is **not** the entire account's lifetime balance. All-time account balances are maintained separately.
- Customer invoices now display **bill, received payment, and remaining due** (or **fully paid** when nothing is owed), consistently in on-screen preview, PNG and PDF.
- Supplier invoices display the **selected period's milk purchases and payments**; the unexplained accumulated due line has been removed from on-screen preview and PNG/PDF exports.
- Historical payment records without a selected billing period continue to use their original payment date/month as a fallback. For accurate old statements, edit those payments to set the month or settlement date range.
- A supplier payment is applied to a filtered statement only when its full settlement date range is inside the selected range. For a long payment period crossing the filter boundary, expand the filter to include the full settlement period.
- The business database identity and Android application ID are unchanged. Always make a verified backup and **never uninstall** the existing app when upgrading.

### Verification

JavaScript syntax checks and sample allocation tests passed. Native Android APK installation, device-specific invoice rendering and upgrade signature compatibility have not been verified here.
