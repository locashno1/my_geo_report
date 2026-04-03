# GEO-Analyse

**Type:** GEO Audit & Optimization Workspace
**Description:** digiboost GEO agency workspace containing both the geo-seo-claude skill system AND client audit deliverables
**Created:** 2026-03-24

## Overview

This workspace powers the digiboost GEO optimization practice serving the DACH market (German, Austrian, Swiss businesses). It combines technical audit capabilities with client-ready deliverable generation.

## Key Capabilities

- **Full GEO Audits**: 5 parallel subagents analyze AI citability, brand authority, content quality (E-E-A-T), technical foundations, structured data, and platform optimization
- **Composite Scoring**: Weighted 0-100 GEO score across 6 categories with detailed findings
- **Client-Ready PDF Reports**: Professional German-language reports (A4 format, digiboost branding, ReportLab-generated) with score gauges, bar charts, and prioritized action plans
- **Auto-Generated Proposals**: 3-tier pricing (Basic/Standard/Premium) with ROI projections based on audit data
- **Monthly Delta Tracking**: Compare audits over time to show client progress and prove ROI (`/geo compare`)
- **CRM-Lite Prospect Pipeline**: Add, qualify, track, and close prospects through the sales funnel (`/geo prospect`)
- **Wikidata & llms.txt Generation**: Entity establishment and AI crawler optimization for clients

## Tech Stack

- **Skills**: Claude Code skill system with 14 specialized sub-skills
- **Scripts**: Python 3.8+ with ReportLab for PDF generation
- **Workflow**: Markdown-first with automated conversion to branded deliverables
- **Market**: DACH region (German language, European business practices)

## Completed Client Work

- EMMEWASSER GmbH: Full audit, llms.txt, Wikidata template
- H. Preiss Consulting: Full audit, schema optimization, platform analysis
