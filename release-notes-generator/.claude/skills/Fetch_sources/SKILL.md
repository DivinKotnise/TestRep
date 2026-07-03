---
name: release-notes-from-sources
description: >
  Use this skill whenever the user wants to generate release notes by pulling source content
  directly from Confluence pages, Jira tickets/epics, or other linked documents — rather than
  pasting in a pre-written feature description. Trigger on phrases like "generate release notes
  from this Confluence page", "pull the Jira ticket and write release notes", "automate the
  release note from JIRA-1234 and this Confluence link", or when the user supplies a Confluence
  URL/page ID and/or Jira ticket key(s) and asks for release note output. Also trigger when the
  user wants to combine a Confluence spec page with linked Jira stories into one feature's
  release notes. This skill handles SOURCING and EXTRACTION; it hands off the actual writing to
  the three-section format defined in release-notes-writer (Introduction / What's New /
  Impacts & Benefits) — always apply that skill's formatting rules to the final draft.
---

# Release Notes From Sources (Confluence + Jira Automation)

A skill for automating release note generation by ingesting Confluence pages, Jira tickets/epics,
and other linked documents, extracting the structured inputs the release-notes-writer skill
needs, and synthesizing them into a draft.

This skill is a **front-end** for `release-notes-writer`. It does not redefine the output format —
once content is extracted and gaps are filled, hand off to that skill's Section 1/2/3 rules
unchanged.

---

## ⚠️ Integration Points (replace before relying on this in production)

This skill assumes an Atlassian MCP connector (Confluence + Jira) is available. The exact tool
names depend on your connected MCP server and will not be known until runtime. Before using this
skill for real:

| Placeholder in this skill | Replace with |
|---|---|
| `tool_search` query terms `"confluence page"` / `"jira ticket"` | Whatever keyword actually surfaces your org's Atlassian tools — confirm via `tool_search` once connected |
| `Confluence:get_page` / `Confluence:search` | Actual tool name returned by `tool_search`, e.g. `Atlassian:confluence_get_page` |
| `Jira:get_issue` / `Jira:search_issues` / `Jira:get_epic_children` | Actual tool name(s) — some MCP servers expose one unified `Atlassian:*` namespace instead of separate Confluence/Jira tools |
| Page ID / ticket key format (`SPACE-PAGE-ID`, `PROJ-1234`) | Your org's actual space keys and project prefixes |
| Field mapping table (below) | Your Jira instance's actual custom field names — these vary per Jira config |

**At the start of every run**, call `tool_search` with keywords like `"confluence"`, `"jira"`,
`"atlassian"` to confirm which tools are actually available this session, and use the real tool
names returned — do not assume the placeholder names above are literal.

---

## Workflow

### Step 1 — Collect source references from the user

Ask for (if not already given):
- Confluence page link(s) or page ID(s) — the primary spec/feature page
- Jira ticket key(s) or epic key — the implementation-level detail
- Any other documents (Slack threads, Google Docs, PRDs) the user wants folded in
- The target release version (e.g. "AIDA V4.14") and capability area name, if not derivable from the source content

Per the agreed scope, this skill handles **one capability area per run**. If the user hands over
multiple unrelated features at once, ask whether they want separate runs or confirm they actually
belong in one combined section.

### Step 2 — Fetch primary sources

1. Call `tool_search` to discover the live Confluence/Jira tool names (see Integration Points).
2. Fetch the Confluence page(s) by ID/URL.
3. Fetch the Jira ticket(s)/epic by key. If an epic key is given, also fetch its linked child
   stories/tasks — these usually contain the granular "what changed" detail the Confluence page
   summarizes at a higher level.
4. If any other documents were provided (Drive links, uploaded files), fetch/read those too.

### Step 3 — Extract the structured inputs `release-notes-writer` needs

Map fetched content into this table — this is the same input schema that skill expects:

| Input Field | Where to look |
|---|---|
| Feature name | Confluence page title, epic summary |
| Feature description | Confluence "Overview"/"Description" section, epic description |
| Problem statement | Confluence "Background"/"Problem"/"Context" section, or epic's "why" — if absent, check linked Jira comments or parent epic |
| Key capabilities | Jira sub-task/story titles and descriptions; Confluence "What's included" or acceptance criteria sections |
| Affected roles | Confluence "Audience"/"Stakeholders" field, or inferred from component (e.g. "Flows" → implementation/integration teams) |
| Expected outcomes or metrics | Confluence "Success metrics", Jira epic's defined acceptance criteria |
| Dependencies | Jira "blocked by"/"depends on" links, Confluence "Prerequisites" section |
| Deployment model | Confluence labels/tags, or a custom Jira field — **replace this row once you know your instance's actual field name** |

Custom Jira fields are instance-specific. Common ones to check (replace with your real field IDs):
- `customfield_XXXXX` → Deployment model / environment
- `customfield_XXXXX` → Target release version
- Labels/components → often a faster signal than custom fields for capability area and affected component

### Step 4 — Fill gaps before drafting

Per your workflow: **do not stop and ask immediately** if something is missing. Instead:

1. Check the epic's parent/linked Confluence page for context not in the ticket.
2. Check linked/blocking Jira tickets for problem statement or dependency detail.
3. Check Jira comments and the Confluence page's revision history/linked pages for anything
   that fills the gap.
4. **Only if still missing** after steps 1–3, ask the user directly — and be specific about
   exactly which field is missing and why it matters (e.g. "I can't find a problem statement —
   the epic jumps straight to the solution. Can you confirm what teams couldn't do before this?").

Never fabricate a problem statement, metric, or capability that isn't traceable to a source.
If you make a reasonable inference (e.g., inferring "affected roles" from component name), flag
it inline as an assumption so the user can correct it in one pass.

### Step 5 — Hand off to release-notes-writer

Once the input table from Step 3 is filled (with gaps resolved per Step 4), write the three
sections following the exact rules in `references/release-notes-writer.md` (a bundled copy of
the `release-notes-writer` skill). Read that file before drafting — it defines line-length limits,
paragraph structure, bullet formatting, and the tone reference table. Do not duplicate or
reinterpret those rules here; this skill only owns sourcing/extraction (Steps 1–4), not the
prose rules themselves.

If the user's environment already has `release-notes-writer` loaded as a separate skill, either
source is equivalent — they're kept in sync. Use the bundled copy as the fallback so this skill
works standalone.

Before presenting the draft, do one traceability pass: every claim in the output should map back
to something pulled in Step 2/3. If a sentence in your draft doesn't trace to source content,
cut it or go back and verify it against the source.

### Step 6 — Present with source trace

After the three-section draft, append a brief (non-published) trace note for the user's review only:

```
---
Sources used: [Confluence page title + link], [Jira keys fetched]
Gaps filled via: [linked ticket/page used to resolve X]
Unresolved assumptions: [anything inferred rather than sourced — confirm before publishing]
```

This block is for verification during drafting, not part of the deliverable — drop it once the
user confirms the draft is accurate.

---

## Common failure modes to guard against

- **Epic description is just a Jira template skeleton with nothing filled in** — go straight to
  child stories' descriptions instead of treating the epic as authoritative.
- **Confluence page is stale relative to the ticket** (scope changed after the page was written) —
  if Jira ticket status/description conflicts with the Confluence page, flag the conflict to the
  user rather than silently picking one.
- **Multiple Jira tickets describe overlapping sub-features** — deduplicate before populating
  "Key capabilities"; don't let the same capability appear twice under different wording.
- **Ticket only has technical/implementation detail, no customer framing** — this is expected;
  Jira tickets are written for engineers. Your job in Step 3 is translating implementation detail
  into the customer-facing capability framing `release-notes-writer` expects, not copying ticket
  language verbatim.
