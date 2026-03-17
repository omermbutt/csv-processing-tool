# CSV Processing Tool 🛠

A browser-based CSV utility built for real client data workflows. Handles messy real-world data with features for JSON field extraction, column manipulation, dynamic filtering, and clean export.

## Features

- **JSON Field Extraction** — parse and extract nested JSON fields from raw CSV columns
- **Column Manipulation** — add, remove, rename, and reorder columns on the fly
- **Dynamic Filtering** — filter rows by value, pattern match, or field presence
- **CSV Export** — clean, properly quoted CSV output ready for downstream systems
- **Browser-Native** — no backend required, runs entirely in the browser

## Use Case

Built to solve real problems encountered during enterprise martech implementations — specifically handling Blueshift beacon event exports, API response payloads, and client data files that contain embedded JSON in CSV columns.

## Tech Stack

```
JavaScript (Vanilla)
HTML / CSS
FileReader API
CSV parsing & quoting logic
```

## Getting Started

1. Clone the repo
2. Open `index.html` in your browser
3. Upload a CSV file and start processing

```bash
git clone https://github.com/omermbutt/csv-processing-tool.git
cd csv-processing-tool
open index.html
```

## Background

Developed as part of client data workflow tooling at [Blueshift](https://getblueshift.com). Iterated through multiple fixes around JavaScript event handling, CSV quoting edge cases, and JSON field traversal for deeply nested structures.

---

*Part of a broader internal tooling suite for enterprise data operations.*
