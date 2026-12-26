# ShelfScan

A single-file, mobile-first personal library barcode scanner hosted on GitHub Pages. It scans book ISBNs with your phone camera, applies a persistent room/shelf tag, fetches metadata automatically, deduplicates entries by ISBN, identifies which shelf a book belongs to, and syncs an AES-256-GCM encrypted CSV (`library.csv.enc`) to your GitHub repository.

## Features

- **Persistent Shelf/Room Tagging:** Lock a shelf label once (`localStorage`) so every scanned book inherits it until changed, with autocomplete from prior shelves.
- **Camera Barcode Scanning:** Uses `html5-qrcode` targeting `EAN_13` (with `UPC_A` fallback), rear camera preference, 1.8s duplicate scan cooldown, Web Audio API tone feedback, torch/flashlight toggle (device/browser dependent), and manual ISBN entry.
- **Metadata Lookup & Offline Queue:** Queries Open Library first with a Google Books fallback for title, author, and series. Saves ISBN + shelf even offline; use **Fetch Missing** in the **Library** tab later.
- **Deduplication & 1-Tap Moves:** Keyed by normalized ISBN. Re-scanning a known book warns instead of duplicating and lets you move it to the active shelf.
- **Shelf Identification Mode:** Scan 1–3 books in the **Shelf ID** tab to check whether all scanned books share the same stored shelf tag or flag mismatches.
- **Encrypted GitHub Sync:** Encrypts CSV output client-side with PBKDF2 (100,000 iterations, SHA-256) + AES-256-GCM and commits/pulls via the GitHub Contents API.
- **Plain CSV Backup & Recovery:** Export a standard CSV (`isbn,title,author,series,shelf,scanned_at`) for Excel/Sheets, and import/merge backups without overwriting existing records.

## Repository Layout

```text
.
├── index.html        # Complete single-file app
├── library.csv.enc   # Created automatically on first "Encrypt & Push"
├── LICENSE.md
└── README.md
