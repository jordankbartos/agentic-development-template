---
description: ""
status: "accepted"
author: ""
date: "2026-07-16"
---

# Functional Programming

## Context / "Why"
Mutable state and side effects lead to unpredictable behavior and hard-to-track temporal coupling bugs. When functions modify external state, testing requires complex setup and teardown procedures. Functional paradigms promote predictability and thread safety by treating data as immutable.

## Decision
Favor functional programming paradigms. Functions should ideally be pure (output depends only on input) with zero side effects.

## Consequences
Safer concurrent code. Easier testability. Requires passing state explicitly rather than relying on class or module variables.
