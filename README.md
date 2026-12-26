# CatalogFix

A lightweight, browser-based CSV cleaner for product catalogs.

## Features
- Reads CSV files locally in the browser (no file upload to a server)
- Detects comma, semicolon, or tab delimiters
- Trims extra whitespace
- Standardizes blank/duplicate column names
- Removes fully empty rows and exact duplicate rows
- Shows a preview and exports a cleaned CSV
- English / Arabic interface

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Create a public GitHub repository named `catalogfix`.
2. Upload `index.html` and `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. Wait for GitHub Pages to publish the site. The URL appears in the Pages section.

## Important
This is the first MVP. It does not yet include payments, user accounts, product-specific validation rules, or server-side processing. Review exported data before importing it into a store.
