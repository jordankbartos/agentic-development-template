---
description: ""
status: "accepted"
author: ""
date: "2026-07-16"
---

# No Over-Broad Error Handling

## Context / "Why"
Catch-all exception blocks mask critical, unrelated bugs by silently swallowing unexpected errors. When over-broad handlers are used to trigger fallback strategies, they often hide systemic failures that require immediate attention. It is always better to crash predictably than to continue in an unknown, corrupted state.

## Decision
Never employ over-broad error handling. Catch only specific, expected exceptions. If an unexpected error occurs, let it propagate and fail fast.

## Consequences
System may crash more frequently during initial development. Hidden state corruption and silent failures are eradicated.
