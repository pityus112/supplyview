# SupplyView

**Plain-Language SBOM Viewer and EU CRA Compliance Report Generator**

SupplyView is a self-hosted, open-source tool that takes CycloneDX and SPDX Software Bills of Materials (SBOMs) and translates them into plain-language reports that non-technical stakeholders can understand.

## What it does

SupplyView answers three questions in human terms:

1. **What components are in this software?** — Components grouped by type with plain descriptions
2. **Which ones have known vulnerabilities and what do they mean?** — Vulnerabilities explained with severity context and actionable advice
3. **Does the documentation satisfy the EU Cyber Resilience Act (CRA) requirements?** — CRA Annex I compliance checklist with gap analysis

## Why it exists

Existing tools generate and display SBOMs in structured tables, but none explains them in accessible language or maps them to CRA obligations. With the CRA taking effect in 2027, millions of open-source maintainers and small software vendors across Europe need a way to produce compliance documentation without hiring consultants.

SupplyView fills this gap: it reads the SBOM, cross-references vulnerability databases (OSV.dev, NVD), and outputs a human-readable HTML/PDF report with a CRA compliance checklist.

## Key features

- **Universal SBOM support** — CycloneDX 1.5/1.6 (JSON, XML) and SPDX 2.3/3.0 (JSON, tag-value)
- **Plain-language reports** — No jargon, no raw CVE numbers — human-readable explanations
- **CRA compliance mapping** — Maps SBOM evidence to CRA Annex I essential requirements
- **Vulnerability cross-referencing** — Integrates OSV.dev and NVD APIs with confidence scoring
- **Self-hosted** — Everything runs locally, no data leaves your machine
- **CLI + Web interface** — Use from the command line or through a self-hosted web UI
- **Docker ready** — Single Docker image for easy deployment

## Supported formats

| Format | Versions | Serializations |
|--------|----------|---------------|
| CycloneDX | 1.5, 1.6 | JSON, XML |
| SPDX | 2.3, 3.0 | JSON, Tag-Value |

## Project status

This project is funded by the [NLnet Foundation](https://nlnet.nl) through the [CodeSupply Fund](https://nlnet.nl/codesupply/).

Currently in development. First release expected in 2027.

## Licence

[EUPL-1.2](https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12)
