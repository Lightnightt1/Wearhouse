WEARHOUSE — BULK SERIAL IMPORT (Nov 30, 2026)
=================================================

Replace ONLY these three files in the ROOT of your GitHub Wearhouse repository:
- index.html
- app.js
- styles.css

Keep your existing config.js, logo files, inventory data and Supabase database.
No SQL migrations or database changes are required.

How to use
----------
1. Sign in as Admin -> Inventory -> Edit item (or Add item).
2. Under "Bulk serial import", choose one of:
   - Import Excel / CSV: accepts .xlsx or .csv. Prefer column header "Serial Number".
   - Scan delivery note: accepts .pdf, .jpg, .png, .webp.
   - Paste serials: one number on each line and click Preview.
3. Carefully check the REVIEW area and correct any OCR mistakes.
4. Click "Add reviewed serials" to stage the numbers.
5. Click the main "Save item" button to save them to Supabase.

Safeguards
----------
- Existing serial numbers are not replaced or deleted by importing.
- Duplicate serials visible to this administrator are skipped.
- Empty new serial fields created by increasing Quantity are filled first.
- The quantity is recalculated from the serial rows.
- Serials linked to past or ongoing delivery records remain protected.
- Database consistency checks still run on Save item.
- No data is written to the database until Save item.

Notes
-----
- Excel should format the serial number column as TEXT; otherwise leading zeros can be lost.
- OCR is experimental, and may misread 0/O or 1/I. Review every extracted serial.
- Excel and OCR readers are loaded from public version-pinned CDNs when needed, so internet access is required for those options.
- File contents are processed in the browser; only reviewed serial numbers are sent to Supabase when the item is saved.
- OCR image/PDF parsing depends on document quality; it may require manual corrections.
