# Agentic Development Template

Starter kit for AI-assisted, spec-driven software projects using [OpenCode](https://opencode.ai).

## Why?

AI agents write better code when they have guardrails. Specs define *what* to build.
Standards define *how* to build it. Agent reviews enforce both. Without these, agents
drift toward generic solutions and accumulate technical debt.

This template gives every new project the same governance skeleton — coding standards,
review agents, spec/ADR templates — so you start with structure from day one.

## Requirements

- [OpenCode CLI](https://opencode.ai) installed
- Node.js (for the `.opencode/` plugin SDK)

## What's Included

- **11 coding standards** covering functional style, composition, DRY, KISS, error handling,
  naming, testing discipline, and more
- **4 review agents** (code, spec, docs — each outputs Pass/Fail with severity ratings)
- **Templates** for specs, ADRs, and standards (with frontmatter and required sections)
- **Placeholder `AGENTS.md`** — filled in per-project with language version, run/test/lint
  commands, and project quirks

## Project Structure

```
.
├── .opencode/          # OpenCode configuration
│   ├── agents/         # Review agent definitions
│   ├── skills/         # Skill definitions (spec-draft, create-adr, create-standard)
│   └── opencode.json   # Slash command bindings
├── docs/
│   ├── adrs/           # Architectural Decision Records
│   ├── specs/          # Feature specifications
│   ├── standards/      # Coding standards (0001-0011)
│   └── templates/      # Spec, ADR, and standard templates
├── AGENTS.md           # AI agent instructions (with {{ }} placeholders)
└── .gitignore
```

## Quick Start

1. Copy the repo (strip `.git`):
   ```
   cp -r agentic-development-template my-new-project
   rm -rf my-new-project/.git
   cd my-new-project && git init
   ```

2. Fill in `AGENTS.md` placeholders — language version, package manager, run/test/lint commands.

3. Install OpenCode plugin SDK:
   ```
   cd .opencode && npm install
   ```

4. Customize standards and templates as needed. Delete any standards that don't apply.
   Add project-specific ones via `/create-standard`.

5. Start building with `/draft-spec <feature-name>`.

## The Workflow

Every feature follows a 7-step cycle:

1. **Draft Spec** — `/draft-spec <feature>` writes a detailed spec from the template
2. **Review Spec** — `/review-spec <spec-file>` checks it against standards and ADRs
3. **Human Approval** — review the spec yourself before coding starts
4. **Implement** — write the code
5. **Code Review** — `/review-code <spec-file>` audits the diff against spec + standards
6. **Docs Review** — `/review-docs <spec-file>` ensures docs match the implementation
7. **Human Review & Commit** — final sign-off before committing

Steps 2, 5, and 6 iterate until each returns `Pass`. The agents are skeptical auditors —
they reject happy-path-only tests, hand-wavey specs, and stale docs.

## Commands

| Command | What it does |
|---------|-------------|
| `/draft-spec <name>` | Writes a feature spec to `docs/specs/` |
| `/review-spec <file>` | Audits a spec against all standards and ADRs |
| `/review-code <file>` | Audits `git diff` against the spec and standards |
| `/review-docs <file>` | Verifies docs match the spec and code changes |
| `/create-standard` | Creates a new coding standard |
| `/create-adr` | Creates a new Architectural Decision Record |
