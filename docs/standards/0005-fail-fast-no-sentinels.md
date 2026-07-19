---
description: ""
status: "accepted"
author: ""
date: "2026-07-16"
---

# Fail Fast, No Sentinels

## Context / "Why"
Sentinel values (like `0`, `None`, or `-1`) hide errors, delay failure, and force every upstream caller to remember to check for them. This creates brittle code paths where failures manifest far from their actual origin. Failing fast ensures issues are caught immediately at the boundary of the error.

## Decision
Fail fast. Raise exceptions immediately when an error state is encountered. Never return a sentinel value to indicate an error state.

## Consequences
Client code must explicitly handle expected exceptions. System crashes earlier on unexpected errors, making them easier to trace.
