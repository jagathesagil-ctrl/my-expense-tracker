# My Expense Tracker — iPhone PWA

This is a free, installable, offline-first web app for personal use.

## What it does
- Password + 6-digit PIN setup
- Encrypted local finance vault (AES-GCM; password-derived key)
- Cash in Hand and multiple bank/account balances
- Manual income and expense entries tied to an account
- Monthly totals and category-wise expense breakdown
- CSV export and encrypted backup/restore
- Offline cache after the first successful load

## Important iPhone setup
A Progressive Web App must be served from an HTTPS website to be installable and to use its service worker. Opening `index.html` directly from the Files app is not enough.

Free option:
1. On your Windows laptop, create a free GitHub account if you do not already have one.
2. Create a new **public** repository named `my-expense-tracker`.
3. Upload all files and folders from this ZIP (keep `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` at the repository root).
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish the HTTPS site.
7. On iPhone, open the published HTTPS address in Safari, wait for it to load once, tap Share → Add to Home Screen → Add.
8. Open the Home Screen icon once while online. The app shell is then cached and can work offline.

## Privacy notes
- The app does not connect to a bank, read SMS, or send transaction data to a server.
- Transaction data is encrypted and stored in this browser's local storage on the iPhone.
- The GitHub Pages host serves the app files only; it does not receive your transaction entries.
- Do not put personal transaction data or backups in the GitHub repository.
- Keep your password and PIN safe. If both are lost, encrypted records cannot be decrypted.
- Download an encrypted backup regularly. Store it privately.
- If you clear Safari website data or remove the app's website data, local records may be erased. Restore from your encrypted backup if needed.

## Important limitation
This is a PWA, not a native App Store app. It appears as an app icon on the Home Screen and can run offline after first load, but iOS may manage website storage. Keep backups.
