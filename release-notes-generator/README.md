# Release Notes Generator

## Objective

Automate the generation of professional, multi-section release notes for enterprise software products by orchestrating a pipeline of AI-powered skills that extract, process, and format release information consistently.

## Workflow

The pipeline executes three sequential skills:

1. **Fetch_sources** — Retrieves raw release data (Confluence pages and Jira tickets)
2. **RN_sections** — Structures content into the four-section template:
   - Title
   - Introduction
   - What's New
   - Impacts and Benefits
3. **MSTP** — Polishes, validates, and outputs final release notes with MSTP style guide for formatting, cross-references, and quality checks

The orchestrator command `generate-release-notes.md` chains these skills, with data flowing through per-run intermediate artifact folders for auditability and debugging.

## Outcome

Consistent, publication-ready release notes that:
- Follow a standardized, audience-friendly structure
- Eliminate manual reformatting and copy-paste errors
- Scale across multiple product releases
- Integrate with Atlassian (Confluence, Jira) for downstream distribution

---

**Tested on:** Laboratory Information System (LIS) release cycles  
**Status:** Multi-skill pipeline active; MCP and skill discovery optimization in progress
