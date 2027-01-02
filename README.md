# LocaFact — 25 Privacy-First Security, Compliance, Payroll, Tax & Developer Tools (`*.locafact.com`)

Zero-upload, browser-local & offline CLI validators for **US, EU, Belgium, UK, Poland, Switzerland, Canada, Australia, and B2B SaaS / AI Engineering** teams — plus deterministic Cloudflare Edge MCP servers & Gemini CLI extensions (`gemini-cli-extension`).

- **Full Product Directory (25 Tools):** https://locafact.com/tools
- **DA 96+ Tool Hub & `llms.txt`:** https://applecore2002-sketch.github.io/
- **LocaFact Render Edge API & MCP:** https://locafact.com/workflows (`https://locafact.com/mcp`)

## 25 Live Security, Compliance, Payroll, Sustainability & Developer Tools (`*.locafact.com`)

| Tool | Official Web App (Zero Upload) | Open-Source MIT CLI | One-Time Pro | Scope |
| --- | --- | --- | --- | --- |
| **US IRS Form W-9 TIN Hygiene & 24% Backup Withholding / CP2100 B-Notice Auditor** | [w9.locafact.com](https://w9.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/us-irs-w9-tin-hygiene-validator) | $39 / $99 | Pre-1099-NEC (due Feb 1, 2027) offline audit: 82 official IRS EIN prefixes, Excel 8-digit SSN catch, SMLLC warnings, 24% Form 945 exposure & 1st/2nd B-Notices |
| **Belgium & EU Peppol BIS 3.0 UBL 2.1 XML Pre-Validator & Builder** | [peppol.locafact.com](https://peppol.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/eu-peppol-bis3-ubl-validator) | €49 / €119 | Mandatory Belgian B2B Peppol BIS 3.0 & EN 16931 UBL 2.1 pre-validator: 0208 KBO/BCE Mod-97, 20+ EAS schemes, R003 BuyerRef & BR-CO-10/15 math |
| **Static OWASP MCP & SKILL.md Security + SHA-256 Pinning Auditor** | [mcpscan.locafact.com](https://mcpscan.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/mcp-skill-security-scanner) | $39 / $99 | Offline OWASP MCP01–MCP06 prompt injection, curl|bash, unpinned npx & SHA-256 rug-pull lockfile scanner + SARIF 2.1.0 CI CLI |
| **Poland KSeF FA(3) XML Pre-Validator & CSV-to-FA(3) Builder** | [ksef.locafact.com](https://ksef.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/pl-ksef-fa3-xml-validator) | €49 / €119 | Mandatory Jan 1, 2027 Polish KSeF FA(3) namespace, 10-digit NIP Mod-11, API 2.4.0+ zero-BOM guard & P_13/P_14/P_15 VAT reconciliation |
| **Australia ATO SuperStream SAFF CSV Validator & 12% SG Auditor** | [superstream.locafact.com](https://superstream.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/au-ato-superstream-saff-validator) | $49 / $119 | Q2 FY26-27 Super Guarantee due 28 Jan 2027: 11-digit ABN Mod-89, TFN Mod-11, APRA USI, SMSF ESA/BSB & 12.0% SG shortfall audit |
| **US State Payroll SUTA ICESA 275-Byte Wage File Validator & Generator** | [icesa.locafact.com](https://icesa.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/us-suta-icesa-275-validator) | $49 / $119 | NASWA/ICESA 275-byte A/B/E/S/T/F builder & validator across 30+ states (due 31 Jan 2027): Excel leading-zero SSN guard & implied-cent S/T/F reconciliation |
| **EU EC Sales List (ESL / German BZSt ZM) & EU-27 VAT Checksum Validator** | [esl.locafact.com](https://esl.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/eu-ec-sales-list-zm-validator) | €49 / €119 | EU B2B reverse-charge returns (due 25 Jan 2027): EU-27 VAT math checksums, domestic/non-EU exclusion & whole-EUR BZSt ELSTER ZM CSV / ESL XML |
| **Canada CRA T4 XML (T619 + T4Slip + T4Summary) Validator & Generator** | [t4.locafact.com](https://t4.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/canada-cra-t4-xml-validator) | $49 / $119 | CRA mandatory >=6 slips XML (due 28 Feb 2027): SIN Luhn Mod-10, 2026 CPP/CPP2/EI caps & T4Summary reconciliation |
| **UK HMRC MTD for ITSA Quarterly Bridging CSV & SA103/SA105 Validator** | [mtd.locafact.com](https://mtd.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/uk-hmrc-mtd-itsa-validator) | €39 / €99 | 2026-27 standard/calendar quarters (Q3 due 7 Feb 2027), SA103/SA105 category map, UK UTR Mod-11 & £30k/£50k/£90k watch |
| **US SSA EFW2 512-Byte W-2 Wage File Validator & CSV Generator** | [efw2.locafact.com](https://efw2.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/us-ssa-efw2-w2-validator) | $49 / $119 | SSA Pub 42-007 512-byte RA/RE/RW/RT/RF builder & deep validator: 2026 $184,500 OASDI cap, 6.2% FICA & Excel SSN/ZIP guard (due 31 Jan 2027) |
| **EU EUDR GeoJSON & TRACES NT Polygon Pre-Validator & Auto-Repair** | [eudr.locafact.com](https://eudr.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/eu-eudr-geojson-validator) | €49 / €119 | EU Regulation 2023/1115 WGS84 geodesic >4 ha check, RFC 7946 winding, Z-strip, bowtie & Lat/Lon repair |
| **EU SEPA ISO 20022 pain.001.001.09 XML Builder & Validator** | [sepa.locafact.com](https://sepa.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/eu-sepa-pain001-v09-validator) | €49 / €119 | Mandatory Nov 2026+ structured PstlAdr builder & deep pain.001 XML inspector across 36 SEPA countries |
| **US 94-Byte NACHA (.ach) Validator & CSV Generator** | [ach.locafact.com](https://ach.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/us-nacha-ach-validator) | $49 / $119 | Byte-exact 94-char PPD/CCD .ach builder & deep validator: ABA Mod-10, Entry Hash & 10-line blocking |
| **US IRS IRIS 1099-NEC & 1099-MISC CSV Validator & Auto-Chunker** | [1099.locafact.com](https://1099.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/us-irs-iris-1099-validator) | $39 / $99 | IRS Pub 5717 hygiene, Excel leading-zero SSN/ZIP catch, 100/250-row UTF-8 chunking & Copy B statements |
| **EU DAC7 & UK HMRC MRDPO DPI-XML v1.0** | [dac7.locafact.com](https://dac7.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/eu-uk-dac7-dpi-validator) | €69 / €149 | EU-27 + UK DPI_OECD v1.0 whole-number xsd:integer XML, existing XML pre-validator, UK UTR Mod-11, €2,000/30-tx safe harbor & A4 Seller Statements |
| **EU E-Invoice Precheck (XRechnung / ZUGFeRD / Factur-X)** | [einvoice.locafact.com](https://einvoice.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/eu-einvoice-precheck) | €29 / €69 | EN 16931 & BR-DE-15 validator, DATEV EXTF & French FEC batch exporter |
| **EU BFSG & DSGVO Compliance Guard** | [bfsg.locafact.com](https://bfsg.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/eu-bfsg-dsgvo-check) | €29 / €79 | WCAG 2.2 AA unrounded contrast precision & DSGVO external CDN/Google Fonts leak scanner |
| **UK HMRC CIS Monthly PDS & CIS300 Reconciler** | [cis.locafact.com](https://cis.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/uk-cis-pds-validator) | €34 / €89 | UK UTR Mod-11, 0%/20%/30% CIS deduction engine, printable A4 PDS batch & CIS300 summary |
| **EU 27-Country Quarterly VAT OSS Reconciler (2026 Rates)** | [vatoss.locafact.com](https://vatoss.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/eu-vat-oss-reconciler) | €39 / €89 | EU-27 2026 VAT rates (incl. FI 25.5%), €10,000 threshold, B2B reverse charge split |
| **Canada CPA-005 1464-Byte EFT Generator** | [cpa005.locafact.com](https://cpa005.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/canada-cpa005-eft-validator) | $39 / $89 | Payments Canada Standard 005 1464-byte A/C/D/Z fixed-width EFT builder & 0YYDDD Julian dates |
| **Australia ATO TPAR.C01 & ABN Mod-89 Validator** | [tpar.locafact.com](https://tpar.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/au-ato-tpar-validator) | $39 / $89 | 628-byte ATO TPAR.C01 generator & 11-digit ABN Modulus-89 checksum validator |
| **Swiss SIX ISO-20022 QR-Bill Batch Validator** | [qrbill.locafact.com](https://qrbill.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/swiss-qrbill-validator) | €39 / €89 | SIX SPC 0200 QR-IBAN vs IBAN, QRR Mod-10 recursive checksum, ISO-11649 SCOR Mod-97 |
| **B2B SaaS Security Questionnaire Local Vault** | [secvault.locafact.com](https://secvault.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/sec-questionnaire-vault) | $39 / $99 | Zero-hallucination SIG Lite / CAIQ CSV matcher from local Markdown/JSON policy vault |
| **AgentSEO Guard MCP (Static HTML SEO Diff Auditor)** | [agentseo.locafact.com](https://agentseo.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/agentseo-guard-mcp) | $29 / $79 | Remote Streamable HTTP MCP & Gemini CLI Extension generating reversible Git diffs |
| **Workflow SEO & GEO Skills + Free SKILL.md Builder** | [skills.locafact.com](https://skills.locafact.com/) | [MIT CLI](https://github.com/applecore2002-sketch/workflow-seo-skills-free) | $19 / $29 | Deterministic SKILL.md generator, robots.txt AI crawler checker & llms.txt validator |

## Install Locally via Homebrew (`macOS` / `Linux` — 18 Formulae)

```bash
brew tap applecore2002-sketch/tools https://github.com/applecore2002-sketch/homebrew-tools
brew install us-irs-w9-tin-hygiene-validator   # US IRS W-9 TIN & 24% Form 945
brew install eu-peppol-bis3-ubl-validator      # Belgium & EU Peppol BIS 3.0 UBL
brew install mcp-skill-security-scanner        # Static OWASP MCP & SKILL.md Scanner
brew install pl-ksef-fa3-xml-validator         # Poland KSeF FA(3) XML (Jan 1, 2027)
brew install au-ato-superstream-saff-validator # Australia SuperStream SAFF & 12% SG
brew install us-suta-icesa-275-validator       # US State SUTA ICESA 275-Byte
brew install eu-ec-sales-list-zm-validator     # EU EC Sales List & German BZSt ZM
brew install canada-cra-t4-xml-validator       # Canada CRA T4 XML (T619/T4Summary)
brew install uk-hmrc-mtd-itsa-validator        # UK HMRC MTD for ITSA (SA103/SA105)
brew install us-ssa-efw2-w2-validator          # US SSA EFW2 512-Byte W-2 (2026)
brew install eu-eudr-geojson-validator         # EU EUDR GeoJSON & TRACES NT Repair
brew install eu-sepa-pain001-v09-validator     # EU SEPA ISO 20022 pain.001.001.09 XML
brew install us-nacha-ach-validator            # US 94-Byte NACHA (.ach) Validator
brew install us-irs-iris-1099-validator        # US IRS IRIS 1099-NEC / MISC CSV
brew install eu-uk-dac7-dpi-validator          # EU DAC7 & UK HMRC MRDPO DPI-XML v1.0
brew install eu-bfsg-dsgvo-check               # German BFSG WCAG 2.2 AA & DSGVO Fonts
brew install sec-questionnaire-vault           # Security Questionnaire Local Vault
brew install au-ato-tpar-validator             # Australia ATO TPAR.C01 & ABN Mod-89
```

## Install in Gemini CLI (`gemini-extension.json` + `GEMINI.md`)

```bash
gemini extensions install https://github.com/applecore2002-sketch/locafact-render-mcp
gemini extensions install https://github.com/applecore2002-sketch/agentseo-guard-mcp
```
