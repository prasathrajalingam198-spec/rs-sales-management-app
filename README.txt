RS Sales Management — Version 2
Brand: RS | Tamilna Mobile & Furniture

FILES
- index.html: app
- manifest.webmanifest: Android install metadata
- sw.js: service worker / basic app-shell cache
- icon.svg: RS app icon

DEMO LOGIN
Username: admin
Password: 1234

FEATURES
- English/Tamil brand presentation and bilingual labels
- Customer name and 10-digit phone
- Product catalogue with barcode/SKU, sale price, cost and stock
- Barcode and QR camera scanner (requires HTTPS, permission and internet for scanner library)
- Add items to bill, totals, payment method, bill number and print
- Stock decrement when a sale is saved
- Dashboard, sales history, monthly sales and estimated gross profit
- Export sales CSV and full JSON backup
- PWA manifest and service worker for Add to Home Screen / app-shell caching

RUN
For basic testing, open index.html in a browser.
For Android installation and camera scanning, host the whole folder on an HTTPS static host.
Open its HTTPS URL in Chrome, allow camera permission, then Chrome menu > Install app or Add to Home screen.

LIMITATIONS / IMPORTANT
- This is a local-storage prototype, not a native APK.
- Records stay in that browser/device. Clearing browser data may erase records.
- Export JSON backups regularly. No cloud sync or multi-device sharing.
- Demo credentials are visible in source and are NOT secure. Do not use for real customer records or production use.
- Barcode/QR scanner reads code text; product details auto-fill only if the code matches a product in your local catalogue.
- Scanner library is loaded from a third-party CDN and therefore needs internet.
- Profit is an estimate based on entered purchase cost; it excludes expenses, tax, returns and adjustments.
- Before production, add secure authentication, backend database, role permissions, HTTPS hosting, backup/restore, privacy controls and tax-compliant billing.
