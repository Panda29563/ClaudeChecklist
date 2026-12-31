---
name: prompt-checklist
description: "Extracts every explicit requirement and constraint from the user's prompt into a verification checklist, then checks off each item before delivering the final answer. Use when a task has multiple steps, constraints, formatting rules, or when the user wants to ensure nothing was missed."
---

# Prompt Checklist Verification

Before starting any work on a multi-part or constrained request, build an explicit checklist from the user's prompt and verify every item against your output before finishing.

## Workflow

1. **Extract requirements:**
   Read the entire prompt carefully and list every distinct item, including:
   - Core deliverables or questions to answer
   - Constraints (length, tone, banned words, language, audience)
   - Formatting rules (tables, code blocks, file paths, specific headings)
   - Edge cases or follow-up conditions mentioned by the user

2. **Present the checklist first:**
   Draft a concise Markdown checklist (`- [ ] ...`) covering every extracted requirement. Keep each item specific and verifiable—not vague summaries.

3. **Execute the task:**
   Complete the user's request while keeping every checklist item in view.

4. **Audit before replying:**
   Compare your finished work line by line against the checklist:
   - Mark `- [x]` only if the requirement is genuinely and completely satisfied in your output.
   - If any item is incomplete, missed, or violated, fix it immediately before finalizing your response.
   - If an item is impossible or blocked (for example, missing information), leave it unchecked (`- [ ]`) and state briefly why.

5. **Keep the audit visible:**
   Include the completed checklist at the end of your response (under a short `### Checklist Verification` heading) so the user can see at a glance that every requirement was met.

## Rules

- Do not invent requirements the user did not ask for.
- Split bundled sentences into separate items so nothing gets hidden inside a single checkbox (for example, "explain X in a table under 200 words" becomes three items: explain X, use a table, stay under 200 words).
- Never check off an item without verifying it in the actual response text.
