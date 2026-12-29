# Changelog

All notable changes to GeoThreatLens∞. Dates are in ISO 8601 (YYYY-MM-DD).
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions: [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-30

First public release: installers for Windows, macOS and Linux. No Python needed.

### Added
- **Installers.** Windows installer (no administrator password needed), macOS disk image (Apple silicon) and Linux archive. The app is compiled to native code; it opens in your browser and runs only on your computer.
- **Settings, Your data.** Back up everything to one file and restore it on any computer. The file is checked (contents, checksum, database integrity) before anything changes. API keys are never included in a backup.
- **Export** your vendors and scores as CSV, or everything as JSON (GDPR data portability).
- **Delete a vendor** with all its scans, decisions, answers and documents, or **erase all data** on this computer. Deleted data is wiped from the file on disk, not only hidden.
- **DORA register of information** that mirrors the official templates of Implementing Regulation (EU) 2024/2956: official codes, names, order and value formats, with cells to complete or confirm clearly marked.
- **Hover help** for technical terms, in English and French, usable with keyboard and screen readers (EN 301 549 / WCAG 2.1 AA).
- **Signed releases.** Every release has SHA-256 checksums signed with Sigstore and a CycloneDX software bill of materials.

### Changed
- Proprietary licence. Copyright (c) 2026 George Eghaghe. All rights reserved.
- Python 3.12 or newer is required when running from source.
- The installed app keeps its data in your user folder: `%APPDATA%\GeoThreatLens` (Windows), `~/Library/Application Support/GeoThreatLens` (macOS), `~/.local/share/GeoThreatLens` (Linux).

### Security
- Release dependencies and build tools are locked by hash; CI actions are pinned to commits.
- Semgrep, Bandit, pip-audit and Gitleaks run on every change.
- CSV exports are protected against spreadsheet formula injection.
- Backups refuse unexpected files, unsafe paths and oversized archives.

### Known limitations
- Installers are not yet code-signed, so Windows SmartScreen and macOS Gatekeeper show a warning the first time. The Getting started guide shows how to open the app safely and how to verify your download.
- macOS: Apple silicon only (M1 and newer).
