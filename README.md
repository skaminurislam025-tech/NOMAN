# AFRIN Commercial Business Management PWA

## Included
- Product and stock management
- Customer and supplier lists
- Sales and purchase entry
- Printable sales invoice
- Expense tracking and simple estimated profit report
- Local browser storage, JSON backup/restore
- Installable PWA shell and offline app loading
- Optional Firebase email/password login and cloud document sync

## 1. Publish on GitHub Pages
1. Create a GitHub repository, for example `afrin-business`.
2. Upload `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, and `icon-512.png` to the repository root.
3. Open Settings -> Pages.
4. Select Deploy from a branch, `main`, `/ (root)`, then Save.
5. Open the published HTTPS URL once while online.

## 2. Enable cloud login and sync
1. Create a project at https://console.firebase.google.com/
2. Add a Web App and copy its Firebase config.
3. In `index.html`, replace the four `PASTE_...` values in `const config` with your project's `apiKey`, `authDomain`, `projectId`, and `appId`.
4. In Firebase Authentication -> Sign-in method, enable Email/Password.
5. In Firestore Database, create a database.
6. Publish the rules from `firestore.rules`.
7. Reload your GitHub Pages website and create an account.

## 3. Offline behaviour and important limitation
The app stores transactions in the browser's localStorage and caches the app shell. When signed in, it attempts to upload the complete business data document to Firestore after a change. It is a starter single-user/single-business implementation, not a production multi-user accounting platform. Do not use it as your only accounting record. Export backups regularly.

For reliable multi-device conflict handling, staff roles, audit logs, GST-compliant invoices/returns, payment ledgers, and safe queued offline writes, a production version needs a more complete database model and testing. Avoid sharing one login between staff.
