---
name: spec-draft
description: Use when the user asks to draft, write, or create a new specification (spec).
---

# Draft a Specification

When asked to draft a specification, you must adhere to the following workflow:

1. **Disable Caveman Mode**: You MUST write specifications in normal mode. Do not use caveman mode for drafting documents.
2. **Use the Template**: You MUST base the new specification on the template located at `docs/templates/spec.md`. File naming should follow the pattern `docs/specs/XXX_descriptive-name.md` (e.g. `001_pyphix-port.md`).
3. **Load Standards and ADRs**: Before filling out the "Standards & ADR Adherence" section, you MUST execute `cat docs/standards/*.md docs/adrs/*.md 2>/dev/null` to load the current rules.
4. **Draft the Spec**: Write the specification clearly. Specs MUST be highly specific and complete, but not overly verbose. Avoid vague or hand-wavey language. Detail exact function names, specific error classes, and explicit architectural boundaries when addressing standards. Ensure you address each standard and ADR explicitly in the designated section.
5. **Save**: Save the new spec in the `docs/specs/` directory.

Do not deviate from the template structure.
