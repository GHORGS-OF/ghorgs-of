# GHORGS-OF/ghorgs-of

Abstract class design: what a `GHORGS-OF/<account>` registry is, and what it
must contain, regardless of which account it's for. Generalized from two
real instances that already exist and differ substantially in scale and
content: `GHORGS-OF/DarienSirius` (274 discovered orgs, a large personal
cosmology -- DISQO_HORSE architecture, Q-cipher, card/tarot clustering) and
`GHORGS-OF/ottopoet-thesean` (12 discovered orgs, no imposed cosmology,
hand-annotated against real, checked content).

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
3. **Honest scale statement** -- how many orgs, how many admin vs. member.
   No registry is required to assert a target/completion percentage against
   some larger architecture; that's optional flavor specific to accounts
   that actually have one (like DarienSirius's DISQO_HORSE), not a required
   field of the class.

## Explicitly optional, not required

- A numbered target architecture (DISQO_HORSE's 366, or any other future
  account's equivalent). Most accounts won't have one, and inventing one to
  match another account's registry format is exactly the kind of
  fabrication this class design exists to prevent.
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
