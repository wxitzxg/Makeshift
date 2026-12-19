# requirement · framing guide

Frame with scene=requirement: goal / scope forks in-frame; approved routes and unrelated scope stay out. Solution facts that change goals or costs go on the map too. Never interview, build trees, or prune — grill's job.

## ① Signals

Any hit → likely requirement (goal unknown, even if tech terms were given):

- New idea, new system, vague wish — "I want to build…", "can we have…".
- Goals, behavior, value unclear — no definition of "what counts as done".
- No existing system to attach to (exists + add/change → increment; behavior deviates → defect).

## ② Facts to seek

Send investigate after these classification-changers (code as needed, not mandatory first):

- **Stakeholders & scenarios**: who uses it, where, what pain.
- **Existing workarounds**: how it's solved today; nearby implementations to learn from.
- **Constraints**: hard limits — compliance, performance, budget, existing commitments.
- **Value anchor**: what outcome counts as valuable — observable signals.

## ③ Map focus

Three priorities (mapping hints, not interview lists):

- **Do vs don't**: scope boundary — this round's targets vs explicit non-goals.
- **Value vs cost**: worth it? Conflicting goals — who wins?
- **Normal vs abnormal behavior**: expected behavior at edges and under failure.

Each fork gets its own goal: `remove the uncertainty of "<fork>"`, backed by facts pointing at goals and constraints; scope bounds that fork. Code facts forming constraints → list a separate solution fork. Never pre-answer solution inside a requirement fork.

## ④ Out of frame

**Invariants (untouchable)**:

- Approved routes, existing interface promises, behavior outside this round's goal — untouched. Touching = breach: stop, re-approve.
- Never pre-write implementation paths into requirement forks. Never piggyback code changes onto requirement talk.

**Typical exclusions (reason + later home mandatory)**:

- Implementation paths, code organization → solution lens; goal unset, "how" waits.
- Explicitly dropped goals: "no X; handled in work item Y".
- Undecided implementation details: not ruled here, not disguised as decided.

## ⑤ Exit

Framing is right when:

- scene=requirement (goal / value / scope undecided), and not "only code path left" (solution) or "attach to existing" (increment).
- Map leads with goal / scope forks, each with depth; every goal concrete — never "what do you want to build".
- Out-of-frame bands written; facts cover stakeholders, outcomes, constraints; scope bounds targets and non-goals; solution forks only with fact backing.
- "A vs B" load-bearing with comparable costs → mark for caller decision. Don't decide.
