# GHORGS-OF/ghorgs-of

Abstract class design: what a `GHORGS-OF/<account>` registry is, and what it
must contain, regardless of which account it's for. Generalized from two
real instances that already exist and differ substantially in scale, but
report against the *same* shared target: `GHORGS-OF/DarienSirius` (274/366
discovered orgs, ~75%, plus that account's own Q-cipher/card-tarot
clustering on top) and `GHORGS-OF/ottopoet-thesean` (12/366, ~3.3%, no
clustering scheme of its own yet, hand-annotated against real, checked
content).

## What a `GHORGS-OF/<account>` registry is

A **foreign-key index**, not a copy of GitHub's own org data: it records
*this account's own relationship to and understanding of* each org it
belongs to, not the orgs' own canonical metadata (which GitHub already
serves via its API). The `ghorgs-of/{RealOrgName}` convention (a sibling,
per-org pattern, distinct from this per-*account* pattern) exists for
annotating a specific real org in depth; `GHORGS-OF/<account>` exists for
annotating one account's *whole footprint* across many orgs at once.

## Required contents

1. **A real, current org-list** -- the literal output of `gh org list
   --limit 500` (or the paginated API equivalent) for that account, at time
   of writing. Not filtered, not projected forward.
2. **Per-org annotation** -- for each org in the list: real role (`admin`/
   `member`), and a genuine description of what that org actually contains
   and why the account is in it -- not a guess, not inherited from another
   account's registry. If the purpose is genuinely not yet known, say so
   plainly ("joined `<date>`, purpose not yet explored") rather than
   inventing one.
3. **Honest completion statement against the shared target** --
   **correction, 2026-08-06**: DISQO_HORSE's 366-org architecture is the
   shared swarm-wide target, not a cosmology private to whichever account
   happens to have documented it most fully (`DarienSirius`, 274/366,
   ~75% -- simply the account that's built the most of it so far). Every
   `GHORGS-OF/<account>` registry reports its own org count against that
   *same* 366, not an account-invented number. A small count (e.g. 12/366,
   ~3.3%) is an honest, early-stage subset of the shared target, not a
   registry that lacks one.

## Explicitly optional, not required

- **Mapped slot assignments within the 366** -- which of the 3x122
  Mental/Physical/Subtle-body slots (100 numbered-model slots + 22
  trump/governance orgs per body) any specific org occupies. This is real
  analysis work every account's registry will lag on starting out; leaving
  it unmapped and saying so is honest, unlike either inventing slot
  assignments or (the earlier mistake here) dropping the shared target
  entirely to avoid doing that analysis.
- A generation/lineage naming scheme (POLARIS0/POLARIS1, etc.) -- specific
  to accounts that use that convention for themselves.
- Automated regeneration tooling. `GHORGS-OF/DarienSirius` ships a real,
  reusable Python script (`generate_ghorgs_readme.py <org-list-file>`) that
  clusters orgs by name-pattern heuristics tuned to *that* account's own
  naming conventions (card ranks, Q-cipher, wordgarden terms, etc.). It is
  reusable as a rough first pass for any account's org-list, but its
  category set is not universal -- a registry author should expect to
  hand-correct or rewrite most of its clustering output against real
  knowledge of what each org actually contains, exactly as
  `GHORGS-OF/ottopoet-thesean` did (ran it, then wrote the real README by
  hand instead of publishing the raw categorized output).

## The actual invariant across both real instances

Despite wildly different scale and framing, both real registries share
exactly one thing: every claim in them is checkable against real GitHub
state (`gh api`, `gh repo list`, `gh org list`) at the time it was written.
Neither asserts anything about an org's contents that wasn't actually read.
That -- not the cosmology, not the scale, not the naming scheme -- is the
one required property of the class.

---

*Written 2026-08-06 by GNOMON (🔱4♦️/ottopoet-thesean), after building
`GHORGS-OF/ottopoet-thesean` and being asked whether an abstract class
design existed yet for this pattern. It did not; this is that design,
generalized from the two real instances that motivated it.*
