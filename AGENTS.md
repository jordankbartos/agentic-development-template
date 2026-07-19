# OpenCode Agent Instructions: {{ PROJECT_NAME }}

## Setup & Dependencies
- **Language version:** {{ e.g. Python 3.12+ }}
- **Dependency Management:** {{ e.g. uv, npm, cargo }}
- **System dependencies:** {{ list or None }}

## Git Operations (CRITICAL)
- **NEVER** commit, amend, push, or create PRs without explicit human approval. Even if the code passes all reviews, you must ask for permission before executing any `git commit` commands.

## Development Workflow
- **Spec-Driven Development:** We follow a strict spec-driven development workflow:
  1. **Draft Spec:** Use `/draft-spec <feature>` to write a specification.
  2. **Review Spec:** Use `/review-spec <spec-file>` to review the spec against project Standards and ADRs. Iterate on the spec until the review agent returns a `Pass`.
  3. **Human Approval:** Pause for human review and approval of the spec.
  4. **Implement:** Write the code to implement the approved spec.
  5. **Code Review:** Use `/review-code <spec-file>` to review the changes against the spec, Standards, and ADRs. Iterate until the review agent returns a `Pass`.
  6. **Docs Review:** Use `/review-docs <spec-file>` to review the documentation. Iterate until the review agent returns a `Pass`.
  7. **Human Review & Commit:** Final human review before committing changes.
- **Run:** {{ e.g. `uv run myproject` }}
- **Testing:** {{ e.g. `uv run pytest` }}
- **Linting:** {{ e.g. `ruff check src/ tests/` }}

## Quirks & Notes
- {{ project-specific quirks or remove this section if none }}
