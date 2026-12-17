---
name: implementation-simplicity
description: "Use when implementing changes. Justify complexity."
version: 2.0.0
author: Hermes Agent
license: proprietary
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [implementation, simplicity]
    related_skills: [simplicity-review]
---
# Implement the smallest change that meets the contract

## When to use

Use before writing code and when applying feedback. Read the repository instructions and the latest approved requirements first. A prototype is not permission to finish a migration.

## Procedure

1. Identify the observable behavior, real consumers, failure policy and scope. In a migration preserve the behavior, not the old transport or data model. Ask before dropping a product feature to simplify code.
2. Locate the narrowest owner that lives long enough. Keep operations, data and cleanup together. Distinguish durable state, one-shot effects and bookkeeping. If a draft ends when a dialog closes but submitted work continues, they have different owners.
3. Check platform and library guarantees before adding synchronization. For each guard, cache, wrapper or extra representation, identify a concrete failure sequence, measured cost or independent policy. First try to remove the need for the mechanism.
4. Name values by domain role and stage. Keep one-use transformations inline when clearer. Extract a boundary when it hides a real policy or enables meaningful reuse, not to pack data that the next line unpacks.
5. Keep feedback separate from the operation's outcome. Do not silently convert failures or cancellation to success. Release resources on every exit and prevent obsolete work from publishing into a replacement context.

## Pitfalls

Fewer lines are not worth weaker isolation, lost errors or broken public contracts. Do not copy a previous fix into a different lifecycle without checking its assumptions.

## Verification

Exercise the changed behavior and the neighboring case most likely to regress. Check analogous paths across the entire authorized diff after feedback. Run repository checks, report omissions, and separate pre-existing defects from regressions. Hand off the exact scope and test results for independent review.
