# AFRIN Commercial Business Management – customer-copy starter

## Included
- Separate customer copy, browser-local data storage
- Customer can change business name, address, contact details and logo
- Product add/edit/delete; customer/supplier add/edit/delete
- Sales and purchase entry, stock update, sales print-to-PDF
- WhatsApp sharing is a manual workflow: save invoice as PDF, then attach it in WhatsApp
- Expenses, simple management estimate, JSON backup and restore
- PWA install/offline app shell
- One-time licence owner/reference record

## Publish a separate copy for each customer
1. Create a new private or public GitHub repository for the customer (prefer private if your plan allows Pages access appropriate to your needs; otherwise use another hosting provider).
2. Upload all files from this folder to the repository root.
3. Settings -> Pages -> Deploy from branch -> main -> /root -> Save.
4. Give the customer the published HTTPS URL and installation guide.
5. Customer opens Business Settings, enters their business profile and uploads logo.
6. Customer data is stored in that browser/device. Ask customer to export backups regularly.

## One-time licence
This starter records licence owner/reference only. It does NOT technically prevent copying or unauthorized reuse. A client-side HTML/JS app cannot securely enforce a paid licence by itself. For stronger licence enforcement, use a server-side activation service or distribute signed builds and manage customer licences contractually.

## Important limitations before commercial sale
This is a commercial starter/demo, not a production-ready accounting package. Sales/purchase transaction editing is intentionally disabled because changing old transactions must safely reverse and recalculate stock and balances. GST tax calculation/returns, multi-device cloud sync, staff roles, audit logs, payment ledger, secure licensing, and automatic PDF file attachment to WhatsApp are not implemented. Invoice prints through the browser; user saves as PDF and attaches manually in WhatsApp. The invoice wording says GST is not charged; have local tax professional verify the business's obligations and invoice wording before use.
