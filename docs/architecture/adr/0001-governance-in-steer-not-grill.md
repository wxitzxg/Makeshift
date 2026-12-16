# ADR 0001: Governance lives in steer, not grill

Date: 2026-12-16 · Status: accepted

## Context

The grilling reference lineage (Matt Pocock's grilling, and our own fore fork of it) grew scope-boundary governance inside the interview skill itself: fore 0.3.1 added horizontal module boundaries with an architecture baseline gate, a vertical management-decision layer with pending preconditions, and an out-of-scope list (commit 472b1b6, later removed from fore main in 66b416a). When porting improvements back to Makeshift's grill, we had to decide where such governance belongs.

## Decision

Makeshift's grill stays a zero-governance interview primitive: it decides how to ask, never who may answer or what may not be touched. Boundary governance — naming the module slice a design tree may grow inside, checking a baseline before grilling, screening returned decision tables for out-of-boundary decisions — belongs to the orchestrator, steer. The architecture baseline lives in `docs/architecture/baseline.md` and steer enforces it as a gate.

## Consequences

- Grill can run Matt-style as a pure interview with no baseline present; under steer it inherits governance from the caller.
- The fore mechanism was not ported wholesale: no vertical axis, no pending preconditions, no cross-repo issue routing in grill (cross-repo routing deferred).
- fore's grilling was reverted to upstream form for this mechanism (66b416a); the divergence is recorded in the fore repository's issue tracker.
