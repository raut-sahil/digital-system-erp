DSYS Store ERP

Offline desktop app (Electron) for store management: inward, outward, stock, and parts allocated to projects, with Excel export, DOCX reports and a custom company logo. Built in the same design and architecture as the Purchase ERP.

Features
Inward: record material received into the store.
Outward: issue material out of the store, against a project.
Stock management: live stock per part, low/out-of-stock indicators, adjustments and returns.
Project allocation: see which parts are assigned to or issued for which project.
Masters: parts, suppliers, projects, categories.
Reports: preview in-app, export to Excel (.xlsx) and DOCX with company header, logo and signature block.
Settings: company details, custom logo (PNG/JPG), database backup and restore.
Users & roles: admin, store, viewer.
Dark / light theme, frameless window with custom title bar.
Tech stack

Electron, sql.js (SQLite persisted to a local file), ExcelJS, docx.

Data location

Data is stored locally in the Electron user-data folder (database file and logo). Use Settings → Backup Database regularly; restore replaces all current data and restarts the app.

Usage flow
Sign in (first run creates the admin) and set company details and logo in Settings.
Add parts, suppliers and projects.
Record Inward when material arrives and Outward when it is issued to a project.
Check Stock and project allocation; export from Reports.

DSYS Purchase ERP

Offline desktop app (Electron) for project-wise purchasing: part master, suppliers, purchase orders, BOM, custom PO PDF templates, and Excel / PDF reports. All data is stored locally in a single SQLite file.

Features
Login & roles: first launch creates the admin account. Roles: admin (everything), store (operations and masters), viewer (read-only). Passwords are hashed with scrypt.
Projects: every PO is raised under a project; per-project PO count and value; "Parts" view lists everything ordered for it.
Part Master: user-entered part codes, UoM, HSN, standard rate, make, preferred supplier. Duplicate codes/names are rejected; parts used on a PO cannot be deleted.
Part Code Series: category prefix + running number (e.g. ELC-0001).
Suppliers: contact, GSTIN, PAN, MSME, state, address (auto-filled into the PO PDF).
Purchase Orders: multi-line POs with per-line GST, auto PO number (PO-0001), status flow Draft → Issued → Received / Cancelled, defaults for terms, bank, payment and delivery.
PO PDF: built-in default format, or a custom template made from your own sample PDF.
PO Templates: import a sample PO PDF; the app detects labels, values and the item table, turns them into fillable fields, and writes new POs on top of the original PDF so the layout is identical. Includes a visual editor (drag, resize, preview) and multi-page item continuation.
BOM: per-project bill of materials; Generate from POs pulls ordered parts, Update prices uses the latest non-cancelled PO rate for that project.
Reports (preview, export to Excel or PDF with company header and logo): PO register, open POs, project-wise parts, BOM, supplier-wise, part-wise, part master, supplier master.
Settings: company details, logo (PNG/JPG), PO defaults, database backup and restore.
Dark / light theme, frameless window with custom title bar.
Tech stack

Electron, sql.js (SQLite in WASM, persisted to disk), ExcelJS, docx, pdf-lib (fills PDFs), pdf.js (analyses sample PDFs in the renderer).

Data location

Data is stored locally in the Electron user-data folder (database file and logo). Use Settings → Backup Database regularly; restore replaces all current data and restarts the app.

Use Settings → Backup Database regularly. The .db backup does not include template PDFs; copy the templates/ folder too. Restore replaces all data and restarts the app.

Usage flow
Sign in (or create the admin on first run) and fill Settings (company, logo, PO defaults).
Add Suppliers, Projects, and Parts.
Optional: PO Templates → Import sample PDF, review detected fields, save, make default if wanted.
Purchase Orders → New PO, pick project/supplier/format, add lines, save, then PDF.
Use BOM and Reports & Export as needed.
