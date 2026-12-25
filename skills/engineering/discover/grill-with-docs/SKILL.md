---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

## Start the session

Call the Skill tool twice: once for "grill", once for "domain-modeling". `grill` supplies the interview, `domain-modeling` writes the glossary and the ADRs. Read `docs/agents/architecture.md` for the layout and the read order. Then open the interview.

## The session layer

The session works at the development design layer, and stays there. Management decisions are settled inputs: whether the work happens, its priority, schedule, staffing and ownership, and business acceptance. Never ask one. When a management decision is genuinely unresolved, record it as a **pending precondition** with an explicit assumption, and continue the design without asking the question and without filing an issue. A pending precondition stays with the design's assumptions, never on grill's out-of-scope list — it is not a filed issue or a parked follow-up.

## Closing the session

When the grill frontier is empty and the user confirms shared understanding, restate grill's out-of-scope list and every pending precondition first: the confirmation covers both. Then do not end on an open note: state how you classify the outcome, with your reasons, and close according to that classification. The user can overrule a classification; if they do, reclassify and continue.

- **Decision**: the conclusion already landed as an ADR or a `docs/architecture/glossary.md` update during the session. Point at it, tell the user they do not need `/to-spec`, and stop.
- **Small change**: one tweak small enough to finish in the current context window. Recommend `/implement`, with reasons.
- **Multi-session build**: work sized to span several context windows. Print only these manual prompts, one step at a time: run `/to-spec`; then run `/to-tickets`. Remind the user to complete both before clearing context, because `/to-spec` synthesizes the current conversation. Do not chain into either skill yourself.

The branch between `/implement` and `/to-spec` is the user's choice. Recommend with reasons, then wait for the user's explicit choice. Never enter either path on your own.
