MYFINANCE 1.0

INSTALL ON IPHONE (free static hosting)
1. Extract the ZIP on a computer. Create a public GitHub repository (e.g. myfinance). Upload index.html, app.js, manifest.json, icon.png, sw.js from this folder to the root. Never upload the separate private November JSON or your backups.
2. In repository Settings > Pages, choose Deploy from a branch, main, / (root), Save. Open the resulting HTTPS URL in Safari on iPhone.
3. Safari > Share > Add to Home Screen > Open as Web App (if shown) > Add. Open from the icon once while online; offline cache is installed on first successful load.
4. In the installed app, open Settings and import MyFinance-November-private.json from Files. Choose November 2026 on Home. Import into the installed app itself, since browser and installed storage may be separate.
5. Configure individual cards, opening balances/dates, billing day and due offset. Review historical generic accounts. Mark actual statement balances manually and update them after repayment.

LOCAL TEST ON COMPUTER
Extract files, open index.html for a quick preview or run `python -m http.server 8000` from the extracted folder, then visit http://localhost:8000. A local HTTP address on your iPhone won't install the offline service worker; use HTTPS hosting for installation. No dependencies or build step.

VOICE: use keyboard microphone to dictate and Review transaction. Browser speech button is optional and depends on browser support; dictation privacy depends on iOS. Always check detected amount/account before saving.

DATA: All data is stored in browser localStorage, not encrypted separately. No remote database or bank sync. Export full backups regularly. Clearing app/site data can delete everything. Do not share backup files publicly. CSV import supports the Money Manager column layout with ISO or day/month/year dates; the supplied private JSON is a conversion of the original XLSX, which the app cannot directly read. Reconcile transfers and card payments manually. Import deduplication for CSV is heuristic and can skip identical legitimate transactions.

PLANNER: Recurring schedules do not debit accounts automatically. Record paid to create a transaction; edit actual amount if variable. Card statements and due dates are estimates, not bank-confirmed. Set confirmed unpaid statements manually; current cycle forecast excludes prior balances and repayments. Savings allocations are planning records, not actual transfers. Calendar export can be imported into a calendar that supports ICS events and alarms; check alerts and remove old events when schedules change. No guaranteed background notifications. Rule-based smart insights, not generative AI. No Face ID lock in this version.
