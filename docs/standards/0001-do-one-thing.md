---
description: ""
status: "accepted"
author: ""
date: "2026-07-16"
---

# Do One Thing

## Context / "Why"
Functions that perform multiple operations are difficult to test, debug, and comprehend. When a function handles multiple levels of abstraction, it obscures the core logic and increases cognitive load. Adhering to the Single Responsibility Principle ensures components remain isolated and maintainable.

## Decision
Functions must do exactly ONE thing and do it well. Extract complex logic into smaller, focused helper functions with clear boundaries.

## Consequences
Smaller functions. Easier testing. Increased file length but lower cognitive load per function.
