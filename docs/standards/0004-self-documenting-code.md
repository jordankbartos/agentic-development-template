---
description: ""
status: "accepted"
author: ""
date: "2026-07-16"
---

# Self Documenting Code

## Context / "Why"
Comments explaining *what* code does often become outdated and devolve into lies as the code evolves. Well-written, expressive code should clearly convey its intent without external explanation. Relying on clear code structure rather than comments ensures the "documentation" always matches the execution.

## Decision
Write self-documenting code. Comments should not exist unless absolutely necessary. If they do exist, they must explain *why* a decision was made (e.g., business logic, weird edge cases), never *what* the code is doing.

## Consequences
Code structure must be exceptionally clear. Outdated and misleading comments are eliminated.
