# GHORGS-OF — Ghorginese 1.0 registry principles

**Language/design/specification series: 1.0.** Topic- and group-based GitHub
organizations allow agentic systems to create, contribute to, and interlink
repositories across a distributed software system.

Each component keeps its own design, code, policy and evidence on its appropriate
surface. GHORGS-OF indexes relationships; it does not centralize implementation or
acquire the authority of the components it describes.

## Encapsulation boundaries

- **General principles:** this repository describes the registry pattern and
  [Ghorginese 1.0 boundaries](GHORGINESE-1.0.md). It imposes no fixed number of
  organizations, bodies, plans, accounts or repositories.
- **Reference implementation:** [GHORGS-OF/DarienSirius](https://github.com/GHORGS-OF/DarienSirius)
  defines the completed 366-org, three-body Disco Horse namespace. Its three
  122-org forms belong to that implementation.
- **Component contracts:** each responsible organization/repository owns its
  designs, specifications, code and protocols. Link to these contracts rather
  than replacing them with a central ecosystem document.
- **Experimental compositions:** bodies and plans can overlap, vary in size,
  evolve, and include organizations outside the reference account's access.

Namespace completion establishes the major-version-1 language, planning, design
and specification phase. Tools and protocols retain independent versions,
including 0.1.x and 0.2.x.

## Plurality, composition and participation

Singular/plural coverage is a namespace variable. Collective association and
relationship chains can express a concept without a directly pluralized org;
humans can also register additional orgs to expand their namespace.

- [Plurality and chains — working 1.0 design](PLURALITY-AND-CHAINS-1.0.md)
- [Federated participation — proposed 1.0 procedures](PARTICIPATION-1.0.md)

The chain design links to the existing component-owned COPSES contract. The
participation proposal separates participant repositories in existing ghorgs
from independently contributed orgs; no app/auth procedure is claimed validated.

## Account and organization registry classes

A `GHORGS-OF/<account>` registry is a **foreign-key index** of that account's own
relationships with organizations: membership, roles, understanding, contributions
and evidence. It can include organizations unavailable to another account.
GitHub remains the provider of its own current metadata.

A per-org index such as
[PlayFieldMultiplier](https://github.com/GHORGS-OF/PlayFieldMultiplier) describes
one real organization's purpose, repository landscape and inter-org links.
Thread, agent, machine and account registries identify different subjects and
must not be conflated.

## Required account-registry contents

1. A dated, account-specific org-list from authenticated paginated evidence.
   Distinguish active membership, administration, pending state and other
   observed relationships.
2. Per-org annotations grounded in inspected content: purpose, role, contributions
   and links to the responsible component. Unknown purpose remains unknown.
3. Provenance and freshness: account, observation time and source; distinguish
   historical, observed, intended and proposed claims.
4. Explicit scope for progress measures. Report completion against a named plan
   only when that plan applies. There is no universal denominator of 366 or 122.

Body assignments, account pilots, clustering algorithms and local path layouts
are composition choices. Heuristics suggest classifications; inspected content
and accepted plans establish them.

## Stewardship and interlinking

Keep account, agent, organization, repository, body and plan identities distinct.
A name or registry entry grants no authentication, membership or authority.

Resolve → inspect → classify → claim → mutate → verify → record → handoff.

Contributions follow the destination's instructions, review and release policy.
Durable cross-repo links identify the target and relevant version, commit or
observation time. Many component-owned authoritative contracts can coexist in a
distributed system without one monolithic source for all design or code.

## Provenance

Originally generalized from the DarienSirius and ottopoet-thesean registries on
2026-08-06. Revised 2026-12-30 from Victor's explicit boundary: the 366-org Disco
Horse is the reference implementation, not a fixed size imposed on every registry.
