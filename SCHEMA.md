# Wiki Schema — Automotive Engineering Knowledge Base

## Domain
Automotive software engineering — standards, technologies, methodology, and tools for ECU development.
Covers AUTOSAR, functional safety, cybersecurity, testing, and related engineering domains.
Focus: **International/overseas market only** — China-specific standards and regulations are excluded.

## Conventions
- File names: lowercase, hyphens, no spaces (e.g., `autosar-classic.md`)
- Every wiki page starts with YAML frontmatter (see below)
- Use `[[wikilinks]]` to link between pages (minimum 2 outbound links per page)
- When updating a page, always bump the `updated` date
- Every new page must be added to `index.md` under the correct section
- Every action must be appended to `log.md`

## Directory Structure

```
wiki/
├── SCHEMA.md           # This file — conventions, structure, domain config
├── index.md            # Sectioned content catalog with one-line summaries
├── log.md              # Chronological action log (append-only, rotated yearly)
├── standards/          # Standard specifications and regulations
│   ├── aspice/
│   ├── autosar-adaptive/
│   ├── autosar-classic/
│   ├── coding-standards/    # MISRA C/C++, AUTOSAR coding, CERT C, naming, memory
│   ├── iso21434/
│   ├── iso26262/
│   ├── misra/
│   ├── safety-standards/    # ASIL, ASPICE process, safety analysis, SOTIF
│   ├── security-standards/  # Cybersecurity, crypto, key mgmt, OTA security
│   ├── sotif/
│   ├── testing-standards/   # Coverage, simulation, test automation
│   └── unr155/
├── technologies/       # Technical domains and systems
│   ├── autonomous-driving/
│   ├── bms/
│   ├── digital-twin/
│   ├── ev-charging/
│   ├── hil-testing/
│   ├── ota-updates/
│   ├── sensor-fusion/
│   ├── sil-testing/
│   └── v2x/
├── methodology/        # Engineering processes and methods
│   ├── ci-cd/
│   ├── code-review/
│   ├── fmea/
│   └── process-standards/    # CI/CD rules, documentation standards
├── tools/              # Engineering tools
│   ├── canoe/
│   └── socketcan/
├── glossary/           # Terminology and definitions (to be populated)
└── best-practices/     # Best practices (to be populated)
```

Each topic directory follows a 5-level structure:
- `1-overview.md` — High-level summary
- `2-conceptual.md` — Core concepts and relationships
- `3-detailed.md` — In-depth technical details
- `4-reference.md` — Reference tables, APIs, specifications
- `5-advanced.md` — Advanced topics, edge cases, expert-level content

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: standard | technology | methodology | tool | concept | glossary | best-practice
tags: [from taxonomy below]
sources: [origin if applicable]
---
```

## Tag Taxonomy

### Standards
- `aspice`, `autosar-classic`, `autosar-adaptive`, `iso26262`, `iso21434`, `misra`, `sotif`, `unr155`

### Technologies
- `autonomous-driving`, `sensor-fusion`, `bms`, `ev-charging`, `sil-testing`, `hil-testing`, `ota-updates`, `digital-twin`, `v2x`

### Methodology
- `fmea`, `code-review`, `ci-cd`, `v-model`, `agile`

### Tools
- `canoe`, `socketcan`, `systemweaver`, `vde`

### Cross-cutting
- `ecu`, `embedded`, `software-architecture`, `safety`, `security`, `testing`, `requirements`

Rule: every tag on a page must appear in this taxonomy. If a new tag is needed, add it here first.

## Page Thresholds
- **Create a page** when a topic appears in 2+ sources OR is central to one source
- **Add to existing page** when a source mentions something already covered
- **DON'T create a page** for passing mentions or things outside the automotive domain
- **Split a page** when it exceeds ~200 lines — break into sub-topics with cross-links
- **Archive a page** when its content is fully superseded — move to `_archive/`, remove from index

## Exclusion Policy
- ❌ China-specific standards and regulations (china-standards, china-regulatory)
- ❌ Generic IT infrastructure (kubernetes, yocto)
- ✅ International standards (ISO, AUTOSAR, UN/ECE, MISRA)
- ✅ Automotive-specific technologies and tools

## Source Attribution
Primary source: [AutoZYX/automotive-claude-code-agents](https://github.com/AutoZYX/automotive-claude-code-agents)
Secondary sources: RAGFlow knowledge bases (AUTOSAR, P145, E245, New_Energy, RPIF, QAC)

## Update Policy
When new information conflicts with existing content:
1. Check the dates — newer sources generally supersede older ones
2. If genuinely contradictory, note both positions with dates and sources
3. Mark the contradiction in frontmatter: `contradictions: [page-name]`
4. Flag for user review in the lint report
