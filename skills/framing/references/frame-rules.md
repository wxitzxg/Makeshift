# Draw the frame · rules

Judge each scene item by this file; produce three columns.

Frame = decision closure + invariant boundary. Split the scene into three **mutually exclusive, exhaustive** regions. Each has admission rules, verified item by item — not by gut listing.

For each candidate, you judge — no user, no grill. Any hit → in-frame:

- **Forks**: undecided, it will fork or force rework later;
- **Changes contract**: decided, it changes locked / observable behavior / external interfaces;
- **No default**: no reversible, cheap, instantly-fixable default exists.

None hit → adopt a default and declare it, or list as exclusion.

| Region | Admission | Output |
|---|---|---|
| In-frame (decision closure) | any of the three | fork + goal + scope + rule hit + depth |
| Out · invariants (no-touch) | source is approved contract / observable behavior / interface promise — not "we don't care", but "nobody may touch" | constraint + source + untouchable |
| Out · exclusions (not this round) | seen but not handled now — reason and later home mandatory. Line vs invariants: invariants are untouchable; exclusions may return later | item + reason + later home |

## Completeness

`in-frame ∪ invariants ∪ exclusions = scene`, pairwise disjoint. Any item in no region → **orphan** → framing incomplete; no snapshot. Giving "seen but not handled" a legal slot is the anti-rot structure: without it, the agent either stuffs it in-frame (map bloat, grill diverges) or silently drops it (orphan, unowned). The three admission rules also gate frame bloat — item by item, most candidates exit on "has a default / touches no contract / prunes nothing".

## Worked example (apiBaseUrl, no orphans)

- Configure the item or not → forks → in-frame, requirement fork;
- Reuse AppConfigMount vs new chain → forks + contract → in-frame, solution fork;
- Config indentation style → reversible cheap default → adopt and declare;
- Default address behavior → contract → out, invariant, untouchable.

All four placed. No orphans.

## Depth

Depth = in-frame order (P0 / P1 / …), not frame size. It orders grill's rounds; it never widens the frame.
