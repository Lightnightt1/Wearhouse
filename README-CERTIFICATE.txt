WEARHOUSE — COMPLETION CERTIFICATE UPDATE
=========================================

What changed
- A "Completion Certificate" action appears on manager-created orders once their status is Completed.
- The document is based on the supplied Completion Certificate POC template.
- Project, client, contact, telephone, commissioning date and notes can be edited and saved separately for every completed order (Admin only).
- Delivery location, completion date, service type, products, quantities, serial numbers, delivery document reference and installation-photo count come directly from the delivery order.
- Waves Technology & Services logo appears on each certificate. The Omantel logo can be toggled on or off for each order.
- The document shows intentionally blank signature fields; it does not claim customer acceptance before signature.
- Print / Save as PDF opens the browser's print dialog. Select "Save as PDF" for a downloadable A4 certificate.

Deploy to GitHub Pages
1. Upload/replace the following files at the repository root:
   index.html
   app.js
   styles.css
   completion-waves-logo.jpg
   completion-omantel-logo.jpg
2. Click Commit changes.
3. Reload your Wearhouse site with Ctrl+F5.
4. Open Delivery / Installation, then open a completed order and click Completion Certificate.
5. Managers: complete Project Name and Client, optionally adjust contact/date/notes and logo, click Save certificate details, then Print / Save as PDF.

Database
- The corresponding Supabase Trade project already has the required certificate_details / certificate_updated_at fields and secured RPC installed.
- No existing orders, products or serial numbers were modified by this update.
- Admin accounts can save certificate fields; employees can view the completed certificate but cannot change its saved details.

Notes
- This is a completion certificate (handover document), not an invoice with monetary charges. The user's supplied reference was titled Completion Certificate.
- Source logos were extracted from the user-supplied DOCX, without changing the site's existing branding.
- A newly generated certificate is not a customer signature. Signatures remain blank for manual authorization.
