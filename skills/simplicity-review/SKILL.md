---
name: simplicity-review
description: "Use when independently reviewing code. Check necessity."
version: 1.0.0
author: Hermes Agent
license: proprietary
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [review, simplicity]
    related_skills: [implementation-simplicity]
---
# Independent simplicity review

## When to use

Use as a read-only reviewer other than the implementer. This complements correctness and security review. Do not edit, approve or merge. Start with the approved scope, failure policy, repository guidance, base and complete candidate, not the author's rationale. Report missing evidence instead of assuming a pass.

## Procedure

1. Compare the full change with its base. Trace production callers, documented consumers, tests and resource lifetimes. Separate new regressions from existing defects and deliberate behavior changes.
2. For each new layer or safeguard, ask: **what breaks if it goes away?** Check whether a framework guarantee, existing owner or simpler data flow already solves it. Verify the guarantee before recommending removal. Look for duplicated state, pass-through wrappers, stale dependencies and names that hide the domain role.
3. Test the counterexample. A registration token may be redundant for one owner with ordered cleanup, but necessary for overlapping owners. A test that invents overlapping registrations does not establish a production requirement. Conversely, an external contract can matter even without a local caller.
4. Trace success, failure, cancellation, replacement and cleanup where applicable. Reject simplifications that weaken isolation or change delivery, errors or recovery. Check analogous paths across the diff and whether tests cover both sides of the behavioral boundary.

## Pitfalls

Do not invent a stricter product requirement, prescribe a favorite pattern, or count lines as evidence. Do not turn unrelated hardening into a merge condition. Escalate serious existing risks separately.

## Verification and output

Give the reviewed revisions, checks actually run and gaps. For each finding cite file and line, evidence, observable impact or maintenance cost, smallest safe change and a way to verify it. Classify as **blocker** (demonstrated contract or safety violation), **decision** (requirement or trade-off unresolved), **simplification** (non-blocking) or **pre-existing**. If none, say so. After fixes recheck the complete candidate, not just the last patch.
