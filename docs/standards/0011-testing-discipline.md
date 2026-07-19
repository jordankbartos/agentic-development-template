---
description: ""
status: "accepted"
author: ""
date: ""
---

# Testing Discipline

## Context / "Why"
Tests that only cover happy paths give a false sense of security. Trivial tests — such as testing that a getter returns a value that was just set — waste CI time without catching real bugs. Meaningful test coverage is the difference between a refactor-friendly codebase and a fragile one. A test suite that is not actively skeptical of the code it validates is a liability, not an asset.

## Decision
Every test must verify meaningful behavior, not implementation details. Tests must cover:
- **Edge cases**: boundary values, empty collections, zero-length inputs, maximum/minimum ranges.
- **Failure states**: expected exceptions, invalid inputs, resource unavailability.
- **Error propagation**: errors must surface correctly through the call stack without being swallowed or transformed incorrectly.
- **Boundary conditions**: transitions between valid/invalid states, off-by-one scenarios.

A test suite that passes only on happy-path inputs is considered insufficient and must be rejected. When a bug is discovered, a regression test must be added before the fix is applied. Reject trivial tests that cannot possibly fail under any realistic scenario. Test behavior, not implementation.

## Consequences
- **Positive**: More robust production code. High confidence during refactoring. Bugs caught early in the development cycle rather than in production.
- **Negative**: Tests take longer to write. Requires discipline to avoid trivial tests posing as coverage. Demand for edge-case thinking adds upfront design cost — this is intentional and valuable.
