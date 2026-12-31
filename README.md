# LocaFact Open Tools — Zero-Upload Browser-Local Compliance & Dev Utilities

All core validation engines below are **MIT-licensed, zero-dependency Node.js / Browser ESM libraries** running **100% locally** (`Content-Security-Policy: connect-src 'none'`). No customer invoices, ABNs, IBANs, UTRs, or NDA security policies ever leave your device.

- **Interactive 10-Tool Directory Hub**: https://applecore2002-sketch.github.io/
- **macOS / Linux Homebrew Tap**: `brew tap applecore2002-sketch/tools` (repo: https://github.com/applecore2002-sketch/homebrew-tools)

## Open-Source Compliance & Developer Toolkit

| Domain | Browser-Local Tool (`connect-src 'none'`) | MIT Repository (`v1.0+`) | Key Standards Covered |
| :--- | :--- | :--- | :--- |
| **EU E-Invoicing** | [eu-einvoice-precheck](https://eu-einvoice-precheck.applecore-mcp.workers.dev/) | [`eu-einvoice-precheck`](https://github.com/applecore2002-sketch/eu-einvoice-precheck) | XRechnung 3.0 (`BR-DE-15`), ZUGFeRD 2.3, Factur-X PDF/A-3 |
| **EU BFSG & DSGVO** | [eu-bfsg-dsgvo-guard](https://eu-bfsg-dsgvo-guard.applecore-mcp.workers.dev/) | [`eu-bfsg-dsgvo-check`](https://github.com/applecore2002-sketch/eu-bfsg-dsgvo-check) | WCAG 2.2 AA / BFSG + DSGVO Google Fonts & tracker leaks + GitHub Action |
| **UK HMRC CIS** | [uk-cis-pds-batch](https://uk-cis-pds-batch.applecore-mcp.workers.dev/) | [`uk-cis-pds-validator`](https://github.com/applecore2002-sketch/uk-cis-pds-validator) | UK 10-digit UTR Mod-11, CIS-340 PDS statements, CIS300 rounding |
| **EU 27 VAT OSS (2026)** | [eu-vat-oss-reconciler](https://eu-vat-oss-reconciler.applecore-mcp.workers.dev/) | [`eu-vat-oss-reconciler`](https://github.com/applecore2002-sketch/eu-vat-oss-reconciler) | Verified 2026 rates (EE 24%, FI 25.5%, SK 23%, RO 21%), B2B reverse charge |
| **Canada CPA-005 EFT** | [canada-cpa005-eft](https://canada-cpa005-eft.applecore-mcp.workers.dev/) | [`canada-cpa005-eft-validator`](https://github.com/applecore2002-sketch/canada-cpa005-eft-validator) | Payments Canada Standard 005 1,464-byte A/C/D/Z + Julian `0YYDDD` |
| **Australia ATO TPAR** | [au-ato-tpar-generator](https://au-ato-tpar-generator.applecore-mcp.workers.dev/) | [`au-ato-tpar-validator`](https://github.com/applecore2002-sketch/au-ato-tpar-validator) | Official 11-digit ABN Mod-89, GST 1/11th, 628-byte `TPAR.C01` |
| **Swiss SIX QR-Bill** | [swiss-qrbill-batch](https://swiss-qrbill-batch.applecore-mcp.workers.dev/) | [`swiss-qrbill-validator`](https://github.com/applecore2002-sketch/swiss-qrbill-validator) | SIX `SPC 0200` v2.0, CH/LI IBAN Mod-97, QR-IBAN IID `30000-31999`, QRR Mod-10 |
| **B2B Security Vault** | [sec-questionnaire-vault](https://sec-questionnaire-vault.applecore-mcp.workers.dev/) | [`sec-questionnaire-vault`](https://github.com/applecore2002-sketch/sec-questionnaire-vault) | Deterministic Okapi BM25 + zero-hallucination `GAP` flagging + GitHub Action |
| **CI/CD SEO & MCP** | [agentseo-guard](https://agentseo-guard.applecore-mcp.workers.dev/) | [`agentseo-guard-mcp`](https://github.com/applecore2002-sketch/agentseo-guard-mcp) | Reversible static HTML SEO/GEO diff + Official MCP Registry + GitHub Action |
| **n8n Render API** | [locafact.com/workflows](https://locafact.com/workflows) | [`locafact-render-mcp`](https://github.com/applecore2002-sketch/locafact-render-mcp) | Deterministic HTML/SVG-to-PNG rendering for n8n & MCP |

## CI/CD GitHub Actions (Zero External Dependencies)

- **Static HTML SEO/GEO**: `uses: applecore2002-sketch/agentseo-guard-action@v1`
- **BFSG / WCAG & DSGVO Privacy Leaks**: `uses: applecore2002-sketch/eu-bfsg-dsgvo-check@v1.1.0`
- **Security Questionnaire Vault Coverage**: `uses: applecore2002-sketch/sec-questionnaire-vault@v1.1.0`
