# Pick the lens · routing

Choose `scene` by the **initial uncertainty** in the scene — the angle to remove uncertainty, not object classification. First table hit wins; then check the guide's §1 signals. Details live in the guides; this file routes only.

| Initial uncertainty | lens | read |
|---|---|---|
| Goal unclear (what / why undecided; no definition of success) | requirement | `references/requirement.md` |
| Existing system; ask is add / change / extend | increment | `references/increment.md` |
| Goal approved; only the code path remains | solution | `references/solution.md` |
| Behavior unchanged, quality target (refactor / coupling / extensibility / migration) | structure | `references/structure.md` |
| Actual behavior deviates (errors / wrong results / recurrence) | defect | `references/defect.md` |
| None hit: clear scene, low-risk reversible tweak | direct | no guide; minimal contract |

## Three constraints

- **Primary, not exclusive**: the lens is the main attack direction, not closing others. Other uncertainties stay in the scene, out of frame this round — record them as exclusions.
- **Same object, new lens = new work**: the same code is a defect from "behavior deviates", a refactor from "behavior unchanged, structure change". Two lenses, two frame tables — never one framing. Lens switch → `references/reframing.md`.
- **Facts before lens**: unsure → return "need light" naming the fact class; the caller fills via investigate. Still ambiguous after light, and the lens itself load-bearing (switching kills the whole frame, costs comparable) → mark for caller decision. Don't decide.
