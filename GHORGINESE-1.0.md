# Ghorginese 1.0 — distributed system design

**Design/specification version: 1.0.0.** Established 2026-12-30 following completion
of the DarienSirius reference namespace.

## Language and component boundaries

Ghorginese uses topic- or group-based GitHub organizations and repositories as
addressable, linked collaboration surfaces. A repository can reference designs,
implementations, issues, protocols and registries in other organizations.
The resulting agentic software system is distributed across these surfaces.

The completed literal namespace in
[DarienSirius/org-list.txt](https://github.com/GHORGS-OF/DarienSirius/blob/main/org-list.txt)
is the vocabulary from which the reference implementation's 1.0 language grammar
will be defined. Completion establishes the vocabulary baseline; semantic rules,
body assignments and protocol implementations can still require further work.

An address `organization/repository` identifies a repository. Relationships such
as `GHORGS-OF/<account>` also record the subject and meaning of an index. Literal
spelling matters: similar names and singular/plural forms can encode different
relationships. Preserve consequential identifiers.

| Entity | Responsibility |
|---|---|
| Account | Authentication identity and its own organizational footprint |
| Organization | Topic/group namespace, membership and repository governance |
| Repository | Component surface with its own contracts, code and evidence |
| Agent | Acting entity with explicit provenance, scope and authority |
| Body | Named composition of organizations under an identified plan/revision |
| Plan | Proposed or accepted assignments, interfaces and change |

These are conceptual boundaries, not a claim that a universal machine-readable
schema is already implemented. Membership, admin role, custody, authorship, pilot
assignment and dependency are distinct relationships.

## Distributed ownership

Keep component designs and code at the responsible repository/org. Registries
discover and interlink components. A registry is authoritative for its own
annotations and provenance, not for everything it links to.

A cross-repo interface should identify producer, consumer, supported version and
evidence. The receiving component governs acceptance. Current state, intended
structure and experiments remain separate. Publication follows each destination's
privacy and visibility policy.

## Human instruction boundaries

A body may contain human-controlled instruction surfaces that the agent layer
cannot write. Enforce this through effective permissions; a convention asking
agents to refrain from writing is insufficient. Registry maintenance must not
escalate agent privileges across such a boundary. AWG51 is the deliberate
human-controlled example in the DarienSirius reference. Record intended policy
separately from evidence of actual repository-level permissions.

## Experimental body composition

The general system fixes no body size or plan count. Bodies can overlap; an
organization can participate in several bodies. Accounts may develop
relationships with organizations unavailable to the core account and form bodies
of their own, including possible 122-org bodies. Such bodies need not be subsets
of the DarienSirius reference.

Victor reserves `bodies-of` and `plans-of` for experimentation. A reserved
conceptual namespace is distinct from verification of an actual GitHub
organization, repository or membership under that spelling.

Aurora-Thesean, Ottopoet-Thesean and Sedlec-Thesean are each expected to pilot one
of the three 122-org reference forms. No account-to-body or organization-to-body
assignment is fixed here. Separate proposals and accepted plans record those
decisions.

## Plurality, composition and namespace expansion

Singular/plural coverage is a variable within a body's namespace. A collective
association can supply plurality through a chain such as
plans-of/collection-of/body-of. The absence of a direct bodies-of name does not
invalidate a completed namespace: a less direct semantic route can use existing
terms, and a human can register a more direct org to expand the space.

See the [working plurality/chain design](PLURALITY-AND-CHAINS-1.0.md), which links
to the existing COPSES component contract and tracks the earlier coverage-tool
references without claiming their implementation has been recovered.

The intended space also admits other humans' and agents' foreign-key rows in
existing topic ghorgs, and independently owned orgs contributed to the namespace.
See [proposed participation procedures](PARTICIPATION-1.0.md). Installation,
account membership, semantic participation and write authority remain separate;
candidate app/invitation procedures still require an evidenced experiment.

## Independent version axes and implementation maturity

| Version | Meaning |
|---|---|
| Ghorginese language/design/specification 1.x | Work defined from the completed namespace and general principles |
| Reference Disco Horse design 1.x | DarienSirius's 366-entity, three-body implementation |
| Tool/package | Its own release, potentially still 0.1.x or 0.2.x |
| Protocol | Its own compatibility and acceptance contract |
| Body/plan revision | A particular experimental or accepted composition |

Namespace completion establishes the major-version-1 planning/design/specification
phase. It does not require experimental assignments to be settled or every
implementation and protocol to have reached 1.0.

