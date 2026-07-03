---
description: Fetch Jira/Confluence source data, generate TWT-format release notes, and evaluate them against the Microsoft Style Guide — end to end.
argument-hint: [release-name-or-jira-filter]
---

# Generate Release Notes

You are orchestrating three skills in sequence to produce a single, style-checked
release notes document. Follow the steps below **in order**. Do not skip a stage
and do not let a later skill silently redo an earlier skill's job.

## Setup

1. Determine the release identifier from the argument: `$ARGUMENTS`
   (e.g. a release name, sprint number, or Jira filter/JQL). If none is given, ask
   the user for it before proceeding — do not guess a scope.
2. Create a run folder for this execution:
   `D:\twtworkshop\runs\<YYYY-MM-DD>_<release-identifier>\`
3. All intermediate and final files for this run live in that folder. Never
   overwrite a previous run's folder.

## Stage 1 — Fetch_sources

1. Invoke the `Fetch_sources` skill with the release identifier / JQL filter
   from Setup.
2. It must pull from both Confluence and Jira via the installed plugin and
   normalize the results into a fixed schema per item:
   `ticket_id, title, type (feature|bug|improvement), description,
   acceptance_criteria, confluence_ref, last_updated`.
3. Write the normalized result to `01_raw_sources.json` in the run folder.
4. **Checkpoint:** If any item is missing a `ticket_id` or has no
   `description` and no `confluence_ref`, flag it in
   `01_raw_sources_warnings.md` rather than dropping it silently. Do not
   proceed to Stage 2 until you've reported these warnings to the user.

## Stage 2 — RN_sections

1. Invoke the `RN_sections` skill, passing `01_raw_sources.json` as the only
   source of truth.
2. It must produce the TWT nine-section release notes structure in Markdown.
3. **Source fidelity constraint:** every bullet or claim must be traceable to
   a specific `ticket_id` in `01_raw_sources.json`. If a section would
   otherwise be empty, state that explicitly (e.g. "No items in this
   category for this release") rather than inventing content.
4. Keep a lightweight inline citation next to each bullet during this stage
   (e.g. `[PROJ-1234]`) — these get stripped in Stage 3, but they make the
   hallucination check in the next step mechanical instead of judgment-based.
5. Write the result to `02_draft_rn.md`.
6. **Checkpoint:** Spot-check that every `[TICKET-ID]` citation in
   `02_draft_rn.md` actually exists in `01_raw_sources.json`. If any citation
   doesn't resolve, fix or remove that bullet before moving on.

## Stage 3 — MSTP

1. Invoke the `MSTP` skill on `02_draft_rn.md`.
2. Its job is **style only** — voice, tense, punctuation, terminology,
   sentence structure, formatting per the Microsoft Style Guide. It must NOT
   change facts, add claims, or alter meaning. If a style fix would require
   changing a fact, flag it instead of silently rewriting it.
3. Strip the inline `[TICKET-ID]` citations from the visible text as part of
   this pass (they've done their job in Stage 2's checkpoint).
4. Produce two outputs:
   - `03_final_rn.md` — the clean, final release notes in Markdown. This is
     the deliverable.
   - `03_style_report.md` — a short log of what was changed and why, for
     traceability/evaluation purposes.

## Final output

1. Present `03_final_rn.md` to the user as the deliverable.
2. Mention `03_style_report.md` is available if they want to see what MSTP
   changed.
3. Do not merge, summarize, or re-edit the final file after Stage 3 — Stage 3's
   output is final.

## Failure handling

- If Fetch_sources returns zero items, stop and tell the user — do not
  generate release notes from an empty source set.
- If any stage's skill is unavailable/not installed, stop at that stage and
  report which skill is missing rather than attempting to improvise its job
  inline.
