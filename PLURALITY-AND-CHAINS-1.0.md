# Ghorginese 1.0 — plurality and relationship chains

**Design/specification series: 1.0. Working design, 2026-12-30.**
This records Victor's composition principles and identifies unresolved rules;
it does not claim a released parser or complete formal grammar.

## Vocabulary and plurality

Singular/plural coverage is a variable within a body namespace. A body need not
register every inflection as a separate organization. Distinguish:

| Axis | Meaning |
|---|---|
| Lexical number | The literal singular, plural, collective or other named form |
| Semantic cardinality | Whether the expression denotes an individual, collection or another declared relation |
| Direct coverage | Whether a specific name belongs to the body's namespace |
| Compositional coverage | Whether a declared chain can express the intended relation through existing names |
| Materialization | Which adjacent relation coordinates resolve to repositories for an observer |
| Authority | What that observer may do at each coordinate |

A collective relation can supply plurality without a directly pluralized noun.
A collection is many-capable; its actual membership count can be zero or one.
Do not infer populated records or multiple instances from the word alone.

Inflection is not universally “append s”: body/bodies is an explicit example.
Preserve literal names and separately record reviewed family/inflection relations.
A singular/plural pair can differ in meaning; it is not automatically an alias.

## Body planning examples

Victor proposed these expressions:

```text
plans-of/body-of
plans-of/collection-of/body-of
```

The first expresses body planning directly through the available body relation.
The second makes the collective association explicit through collection-of.
These are design examples whose exact typed reading still needs specification;
they are not assertions that particular repositories or records already exist.

The 366-name DarienSirius reference contains BODY-OF, PLANS-OF, Collection-Of,
Collections-Of, Container-Of and Containers-Of. It does not contain bodies-of.
That literal coverage gap does not invalidate the completed reference namespace.
A less direct semantic route can use existing terms; a human can choose to
register a more direct organization when expanding a namespace.

Preserve the supplied expression for meaning and reporting. Record observed
canonical GitHub spelling independently. Do not replace BODY-OF with a hypothetical
bodies-of organization, or rewrite a plural relation as a singular alias.

## Finite chain semantics

The component-owned [COPSES contract](https://github.com/TypesAndLevelsOf/GHORGS/blob/main/_/AS/COPSES/README.md)
already describes a finite ghorginese route. Its
[state model](https://github.com/TypesAndLevelsOf/GHORGS/blob/main/_/AS/COPSES/STATE-MACHINE.md)
keeps namespace nodes, adjacent repository coordinates, population, validation
and observer authority independent. This document adds plurality requirements
and links to that contract rather than replacing its design.

For an ordered symbolic chain A/B/C, adjacent repository coordinates are A/B
and B/C. GitHub does not make A/B/C a nested organization hierarchy. Files or
records inside a repository are another materialization choice and need their
own explicit binding.

Thus plans-of/collection-of/body-of supplies two adjacent probes:

```text
plans-of/collection-of
collection-of/body-of
```

An unavailable coordinate does not prove its owner namespace absent or the
expression meaningless. Do not claim an end-to-end joined route from successful
name lookup alone. Longer expressions retain order; associativity, scope and
typed evaluation must be declared rather than silently assumed.

The requested finite route is the inspection boundary. Following every registry
and membership reachable from a node is a separate traversal.

## Coverage reporting requirements

A future coverage utility should record the literal input, body/plan revision,
family relation, direct-name presence, candidate compositions, observer/time,
node observations, adjacent edge observations and authority separately.

Distinguish unavailable-to-observer from proven absence. Identify whether a
composition is proposed, schema-compatible, partially materialized, or validated
end-to-end. A heuristic route suggestion is not proof of semantic equivalence.

## Prior tools and open work

[DarienSirius#5](https://github.com/GHORGS-OF/DarienSirius/issues/5) refers to
of-coverage.py, including a --json mode. The current published ghorgs-core tree
and the checked main-branch history do not contain that file. Its historical
implementation remains unlocated; it must not be silently replaced or credited
as a newly implemented tool.

[ghorgs-core#6](https://github.com/GHORGS-OF/ghorgs-core/issues/6) proposes
conjugation expansion, probing and topology classification, and points to a
historical Node prototype. This is evidence of planned/prior work, not proof
that the Python implementation ships. The checked current
TOOLS-OF/local-agent-discovery main tree did not expose that named prototype.

The [GHORGS semantic ladder](https://github.com/TypesAndLevelsOf/GHORGS/blob/main/registry.json)
is additional prior vocabulary for singular/plural and collective forms. Its
historical classifications are inputs to review, not universal automatic
inflection rules.

Remaining design decisions:

- Define explicit irregular families, collective operators and extensible forms.
- Specify container/entity typing, scope and the interpretation of repeated or mixed chains.
- State when two routes are equivalent, directional, or merely related.
- Specify foreign-key and collection-membership records needed to execute joins.
- Recover and evaluate the earlier coverage utility before selecting implementation ownership.

The completed reference vocabulary supports these major-version-1 design tasks.
Tools and protocol implementations keep their independent maturity/version.

