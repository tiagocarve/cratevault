# CrateVault

A local-first music collection browser and catalog tool for scanning local music folders, viewing cover art or manifest tables, auditioning audio previews, and logging ratings, tags, and source notes.

## Expected Collection Folders

CrateVault is designed to work with structured music collection folders such as:

- `Albums_and_Tracks/`
- `Bootlegs_and_Live/` (including `Artist - YYYY-MM-DD - Venue - Source` naming)
- `DJ_or_Reference_Audio/`

## How Storage & Exports Work

- **Local folder access:** Scans selected local directories in the browser without uploading your audio library to a remote server.
- **Browser persistence:** Ratings, tags, notes, and archive statuses are stored locally in `localStorage`.
- **Exports:** You can export your catalog metadata and ratings as **CSV** or **JSON** at any time.
