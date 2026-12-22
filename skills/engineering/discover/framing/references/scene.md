# Pick the lens · routing

Choose `scene` by the **initial uncertainty** in the scene — the angle to remove uncertainty, not object classification. The table is an index only: when signals overlap, read the guide's §1 signals item by item; if still tied, choose the initial uncertainty whose removal keeps later discussion from resting on a wrong premise. Details live in the guides; this file routes only. Vocabulary is defined in `SKILL.md` § Nouns.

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
- **Same object, new lens = new work**: the same code is a defect from "behavior deviates", a refactor from "behavior unchanged, structure change". Two lenses, two Frame snapshots — never one framing. Lens switch → `references/reframing.md`.
- **Facts before lens**: facts needed to pick a lens are missing → return `need light + gaps[]` naming the gap class; the caller fills via investigate. Still ambiguous after light, and the lens itself load-bearing (switching kills the whole frame and forces a full re-shoot) → mark for caller decision. Don't decide.

One lens per snapshot. A changed lens is re-shot with a diff; never share one framing across two lenses. Why: a wrong lens makes every later question ask the wrong thing, while first-table-hit answers on overlapping signals before checking them.