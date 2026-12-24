# Duplicate File Finder

A single-file, offline tool that finds exact duplicate files in your browser. Files never leave your computer.

## Use

1. Download `index.html` and open it in Chrome or Edge.
2. Select files, choose a folder, or drag files onto the page.
3. Optionally filter by file type and minimum size.
4. Click **Scan for duplicates**.

## How it works

- Files are grouped by size first.
- Only groups with matching sizes are hashed with SHA-256.
- Files count as duplicates only when size and SHA-256 both match.
- It suggests one copy to keep: oldest, newest or shortest filename.

## Features

- File or folder selection, drag and drop
- File-type and minimum-size filters
- Duplicate groups and recoverable-space estimate
- Copyable text report and CSV export
- **Never deletes anything automatically**

## Limitations

- Folder selection uses the browser's `webkitdirectory` feature and works best in Chrome or Edge.
- Finds byte-for-byte duplicates only, not similar photos or near-duplicate documents.
- Very large files need browser memory for hashing.

## License

Free for personal, non-commercial use. Selling it, bundling it into a paid product, or using it in a business requires written permission. See [LICENSE](LICENSE).
