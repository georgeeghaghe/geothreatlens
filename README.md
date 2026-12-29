# GeoThreatLens∞

**Local-first vendor risk intelligence.**

Assess the cybersecurity of any vendor from public evidence, weigh it by what that vendor means to your own business, and turn it into decisions: questions to ask, fixes to request, approval with conditions, weekly monitoring and regulatory records such as the DORA register of information. Runs on your own computer: no account, no tracking, your assessments never leave your machine.

## What it does

- **Scan:** 11 public checks per vendor (breaches, exposed services, known vulnerabilities with EPSS and CISA KEV, TLS, stolen logins, email and web security, look-alike domains, the providers it depends on).
- **Weigh:** a published scoring method and likelihood × impact for your organisation (ISO/IEC 27005, NIST SP 800-30).
- **Ask:** a questionnaire chosen for each vendor. No evidence, no credit.
- **Fix:** standard remediation, tracked from asked to closed.
- **Decide:** approve, approve with conditions, or reject, with an audit record.
- **Watch:** weekly re-scans, alerts and a risk forecast.
- **Comply:** DORA register of information that mirrors the official templates of Implementing Regulation (EU) 2024/2956, plus references to NIS2, GDPR, ISO/IEC 27001, ISO/IEC 42001 and the EU AI Act.
- **Explain:** three reports for three audiences (executive, technical, procurement), in English and French, built to EN 301 549 / WCAG 2.1 AA.

## Download

Get the latest version from the **[Releases](../../releases/latest)** page. No Python or other software needed.

| Computer | File | Requirement |
|---|---|---|
| Windows | `GeoThreatLens-<version>-windows-x64-setup.exe` | Windows 10 or 11, 64-bit |
| macOS | `GeoThreatLens-<version>-macos-arm64.dmg` | macOS 13 or newer, Apple silicon (M1 or newer) |
| Linux | `GeoThreatLens-<version>-linux-x86_64.tar.gz` | 64-bit, Ubuntu 22.04 / Debian 12 / Fedora 36 or newer |

Installation takes about 3 to 5 minutes on Windows and macOS, 2 to 3 minutes on Linux. The installers are not yet code-signed, so Windows and macOS show a warning the first time; the guide shows how to open the app safely.

**Step-by-step guide with screenshots:** [Getting started (English)](docs/GeoThreatLens_Getting_Started.pdf) · [Guide de démarrage (français)](docs/GeoThreatLens_Guide_de_demarrage.pdf)

## Documentation

- [Project documentation (PDF)](docs/GeoThreatLens_Project_Documentation.pdf): design, methodology, security, accessibility and quality assurance.
- [Changelog](CHANGELOG.md): what changed in each version.

### Verify your download

```bash
sha256sum -c SHA256SUMS --ignore-missing
cosign verify-blob SHA256SUMS --bundle SHA256SUMS.sigstore.json \
  --certificate-identity-regexp "^https://github.com/georgeeghaghe/geothreat-lens/" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

On Windows: `Get-FileHash -Algorithm SHA256 <file>` and compare with `SHA256SUMS`.

## Feedback and support

- [Give feedback](../../issues/new?template=feedback.yml)
- [Report an issue](../../issues)
- Security problems: please use **Report a vulnerability** on the Security tab, never a public issue.

## Licence

Proprietary software. Copyright (c) 2026 George Eghaghe. All rights reserved. You may use the official releases; copying, modifying, reverse engineering or redistributing the software requires written permission. See [LICENSE](LICENSE).

Created by **George Eghaghe** ([github.com/georgeeghaghe](https://github.com/georgeeghaghe)).
