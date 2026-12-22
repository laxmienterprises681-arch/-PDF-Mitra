PDF Mitra - consolidated browser/PWA-ready build

GitHub update:
1. Open your repository: laxmienterprises681-arch/-PDF-Mitra (remove the space in the owner name).
2. Open index.html, choose Edit (pencil), select all old code, and replace it with the contents of this index.html.
3. Commit the change to the main branch.
4. Wait for GitHub Pages deployment to finish, then refresh the site.

Implemented in this browser version:
- PDF viewer
- Merge PDF
- Split PDF by page ranges
- Image to PDF (JPG/PNG)
- Image-based PDF compression (rasterizes pages; text is no longer selectable)
- Add text to first page
- Draw and apply a signature to first page
- PDF text extraction to DOCX (not OCR; complex layout may change)
- Dark mode and local recent-activity list

Important:
- This is a web app/PWA-style browser build, not a compiled native Android APK.
- PDF libraries are loaded from CDNs, so internet is needed when opening the app.
- Files are processed locally in the browser; do not close the page during processing.
- AdMob is not included. Native AdMob requires an Android app wrapper/SDK and real AdMob app/ad-unit IDs.
- Scanned PDFs need OCR for text extraction; OCR is not included.
