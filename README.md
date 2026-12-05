##DSYS Inventory ERP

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

Gallery
<img width="1363" height="858" alt="image" src="https://github.com/user-attachments/assets/a8496513-a810-4412-8bb9-3f3155e6059d" />
<img width="1354" height="858" alt="image" src="https://github.com/user-attachments/assets/61b74037-7b9b-4360-93ad-8137aed6e175" />
<img width="1358" height="854" alt="image" src="https://github.com/user-attachments/assets/6915db68-9b33-46a2-a5eb-4948a0fb2b12" />
<img width="1358" height="857" alt="image" src="https://github.com/user-attachments/assets/db6959fc-0d82-418c-9df7-0d0a867499b6" />
<img width="1354" height="854" alt="image" src="https://github.com/user-attachments/assets/06152d42-3169-4703-9409-ce8892cbf891" />
<img width="1353" height="858" alt="image" src="https://github.com/user-attachments/assets/1cbafd5a-7f39-4da3-9c70-5015ed8eec1e" />
<img width="1356" height="858" alt="image" src="https://github.com/user-attachments/assets/d34fc9e5-4c0b-4321-bfee-dedd34ea8a53" />
<img width="1356" height="852" alt="image" src="https://github.com/user-attachments/assets/e5063696-851a-439f-9c04-2d000ff404c2" />
<img width="1355" height="857" alt="image" src="https://github.com/user-attachments/assets/68d4f7f8-21d5-4a10-84de-e7fa01068296" />
<img width="1351" height="855" alt="image" src="https://github.com/user-attachments/assets/559cb455-2f2b-4785-acaa-fc6c7ce79f52" />
<img width="1355" height="857" alt="image" src="https://github.com/user-attachments/assets/4f6d086c-a06c-4875-98ce-9e9c176e8b33" />
<img width="1350" height="860" alt="image" src="https://github.com/user-attachments/assets/fda84ae0-23a6-461f-a752-401be4890fca" />

##DSYS Purchase ERP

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
