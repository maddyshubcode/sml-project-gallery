SML PROJECT GALLERY V3 - LOCAL FIRST
====================================

FILES
index.html
app.js
vendor/pdf.mjs
vendor/pdf.worker.mjs

HOW TO USE
1. Extract this ZIP, keeping the folder structure.
2. For GitHub Pages, upload index.html, app.js, and the vendor folder to the same repository root. Enable GitHub Pages for that repository.
3. Open the site in a modern browser. After the site files load, all PDF processing, images, metadata, and search stay local in that browser. No cloud upload, remote APIs, analytics, or CDN calls are made by the app.
4. Import a local PDF, review pages, and save to IndexedDB.
5. Use Backup / Restore to download an offline JSON backup. Keep a copy outside your browser.

IMPORTANT PRIVACY / OFFLINE NOTES
- GitHub Pages serves the static app files, not your project data. A first visit needs network access to obtain the static files; subsequent fully offline visits depend on browser cache. For guaranteed offline availability, serve the same files from a local static HTTP server (not file://), with no network connection.
- Opening index.html directly via file:// may block JavaScript modules or PDF workers due to browser security restrictions.
- This release has no service worker, so offline reopening from GitHub Pages is not guaranteed without a cached copy. The application makes no network requests after static files are loaded.
- All project PDFs, page images, thumbnails, and metadata are stored in IndexedDB in your browser profile. Storage is device- and origin-specific. Use the backup feature regularly.
- Scale and title-block detection are best-effort text parsing from searchable PDF text. Scanned PDFs with no embedded text are not OCRed. Set sheet size/scale manually during review when needed.
- Full-resolution images are rendered up to 2600 px along the longest dimension to manage local storage. Source PDFs are retained in IndexedDB for original resolution.
- Backup is a single JSON file containing Base64-encoded images and PDFs; large libraries may exceed browser memory or storage limits. Restore merges by record ID and never overwrites matching IDs.
- Copy Reference Link is a local browser/origin-specific URL; it is not shareable across devices unless the same record IDs are restored there.
- This version uses a new IndexedDB database named sml-gallery-local; earlier V2 browser data is not automatically migrated.

PDF.js (Mozilla) is vendored locally. See LICENSE-PDFJS.txt.
