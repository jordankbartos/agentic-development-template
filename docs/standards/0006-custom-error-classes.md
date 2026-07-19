---
description: ""
status: "accepted"
author: ""
date: "2026-07-16"
---

# Custom Error Classes

## Context / "Why"
Generic built-in exceptions like `ValueError` or `RuntimeError` make it difficult for client code to reliably catch and handle specific failure modes. Overusing them forces consumers to parse error strings to determine the root cause, which is fragile and error-prone. Custom domain exceptions provide explicit contracts for error states.

## Decision
Define and use custom error classes for domain-specific errors. Only use built-ins when they perfectly describe the language-level violation.

## Consequences
More boilerplate for error class definitions. Far more robust and granular error handling in client code.
