# Docrest, Document Toolkit

Free, private document toolkit (scanner, PDF tools, OCR) that runs entirely in the browser (installable PWA). No mandatory account, ads or analytics. Processing and history are local. Files leave only through user-selected sharing or peer transfer. Static hosting serves app assets.

Live app: https://akiburrahman524-cyber.github.io/docrest/

Release bundle (includes source/ and site/): https://github.com/akiburrahman524-cyber/docrest/releases/tag/v1.0.1

Original work. Not affiliated with, derived from or endorsed by any other scanner app.

## Features
Scan with live edge detection, perspective crop, manual brightness/contrast/colour/sharpness/shadow correction, filters (Original, Magic, B&W, Gray, Lighten, Whiteboard), erase marks, multi-page documents, reorder/rotate/delete, ID card (front and back on one A4 page), book mode (split a two-page spread), import images and PDFs, merge, extract/split, compress, password lock, sign, watermark, timestamp, OCR (English, Bangla, Hindi, Arabic, Urdu), export to PDF / JPG / PNG / one long image / TXT / Word, QR scan and create, phone-to-PC direct transfer (WebRTC).

## Not included (needs online AI or more work)
Translation, formula and handwriting recognition, photo restore, PPT export, measure.

## Develop
```
npm ci --ignore-scripts
node build.mjs          # outputs dist/
python3 -m http.server -d dist 8000
```
Deploy `dist/` to any static host. To publish an update bump `VERSION` in `public/sw.js` and `src/lib.js`, add a line to `CHANGELOG.md`.

See `docs/ARCHITECTURE.md`.

## Release caveats
Guest tools work without login. Create account is a clearly marked coming-soon information button, not a fake account. No cloud sync, visitor analytics or backend is configured. Local history is not encrypted and is not a backup. Device memory/storage constrain usage. Import limit: 40 MB per file, PDF up to 100 pages. Transfer limit: 100 MB total.

PDF lock is legacy RC4-128, not suitable for sensitive files. Erase marks is cosmetic and keeps originals, not secure redaction. High-quality PDF export preserves source page content. Send to PC pairs manually and sends selected files, not automatic continuous sync; STUN sees network metadata, no TURN relay is configured.

Tested in headless Chrome at mobile width, not on physical iPhone/Safari. No claim of CamScanner quality parity or security certification. See SECURITY.md and docs/TESTS.md.

Source is inside source/ in the release ZIP, along with package-lock.json for reproducible builds. The GitHub Actions workflow deploys the prebuilt site/ folder from the same ZIP.
