---
description: ""
status: "accepted"
author: ""
date: ""
---

# Favor Composition Over Inheritance

## Context / "Why"
Inheritance creates tight coupling between parent and child classes, making code brittle. Deep class hierarchies are difficult to reason about, and changes to base classes ripple unpredictably through subclasses. Using inheritance purely to share utility methods — without a genuine is-a relationship — is a well-known anti-pattern that couples unrelated concerns. Additionally, inheritance hides control flow by burying implementation across a multi-level hierarchy.

## Decision
Prefer composition (has-a) over inheritance (is-a) for code reuse. Use protocols, interfaces, or duck-typing for polymorphism. Only use inheritance when there is a genuine is-a relationship AND the subclass does not violate Liskov substitution. Never inherit purely to gain access to shared utility methods. Prefer standalone functions and dataclasses over deep class hierarchies.

## Consequences
- **Positive**: Flatter, more flexible code structures. Easier to test in isolation. Changes to one component do not cascade through a hierarchy.
- **Negative**: May require slightly more boilerplate for delegation in simple cases. Acceptable trade-off for long-term flexibility and testability.
