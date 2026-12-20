# Super Business Calculator (mobile-first PWA starter)

## Quick test on Android
1. Extract this ZIP.
2. Open `index.html` in Chrome (or your file manager's browser option).
3. The calculator, product list, billing, expenses and reports work in the browser.
4. Data is stored in that browser's local storage. Do not clear browser data without exporting a backup.

## Important installation limitation
Opening `index.html` as a local file is for testing. Chrome PWA installation and offline service-worker support require the files to be hosted on an HTTPS website. Upload these files to an HTTPS static host (for example GitHub Pages) and then open that HTTPS address in Chrome; use Chrome menu > Add to Home screen / Install app.

## Current scope
This is an early working prototype, not a production-ready accounting or tax application. It currently supports simple sales totals, local product stock, expenses, reports and JSON backup/restore. It does not yet include GST tax invoice compliance, invoice PDF export, multi-user sync, secure cloud backup, or English/Gujarati/Hindi translation. Verify calculations and take backups before using it for real business records.
