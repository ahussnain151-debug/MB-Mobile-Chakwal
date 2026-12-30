M.B MOBILE SHOP MANAGER — VERSION 8
===================================

WHAT IS INCLUDED
- Existing v7 records remain compatible; the app uses the same local data key and adds new collections without intentionally clearing old records.
- Stock + IMEI management with duplicate IMEI check on new stock entries.
- Cash sales with multi-phone receipt, stock deduction and customer balance.
- Installment agreements, advance/payment history and payment receipts.
- Shop signature saved once and printed on receipts.
- Receipt image export: open a cash-sale or installment-payment receipt and tap "Save receipt image to phone / PC". A PNG file is downloaded to the device's Downloads/files area. Android browsers may ask where to save it.
- Daily shop expenses / cash book.
- Returns and exchange log. Old phones are only added back to saleable stock when "Restock - tested working" is selected. New phone stock is deducted for exchange.
- Monthly/yearly profit reports subtract expenses; installment profit is recognized proportionally as payments are received.
- Backup / Restore and PWA offline support.

INSTALL ON PC
1. Extract this ZIP.
2. Open index.html in Chrome or Edge for local use.
3. For installable PWA/offline caching, host the folder on HTTPS and use browser menu > Install app.

INSTALL ON ANDROID
1. Host this folder on an HTTPS website/static host.
2. Open the website in Chrome, load once, then menu > Install app / Add to Home screen.
3. Receipt PNGs are downloaded to the phone's Downloads/files area. The app cannot force saving directly into Gallery on every Android browser.

IMPORTANT: PHONE-PC SYNC
This ZIP is still an offline-first local build. Data on Android and PC is stored separately. Real automatic shared sync requires a hosted database/API, authentication, deployment, and configuration credentials. Those services and credentials were not provided, so automatic phone-PC sync is NOT enabled in this ZIP. Until a sync backend is deployed, use Backup / Restore to transfer data between devices. Do not treat separate devices as synchronized.

DATA SAFETY
- Export a JSON backup before upgrading or entering live shop data.
- Test cash sale, installment, return, exchange, expenses, receipt image export and restore using sample records first.
- Returned phones marked "Hold for inspection" or "Damaged / repair" are not automatically added to saleable stock.
- This is a single-user local PWA build, not a production multi-user accounting platform.
