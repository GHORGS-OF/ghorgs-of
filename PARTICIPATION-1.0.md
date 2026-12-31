# Ghorginese 1.0 — federated participation design

**Design/specification series: 1.0. Proposed procedures, not validated deployments.**

Victor's current accounts and agents are the starting population. The intended
space also admits other humans and their agents, with account-specific
relationships, foreign-key records and independently contributed organizations.

## Two participation directions

| Direction | Intended contribution |
|---|---|
| Participant into an existing ghorg | A repository/record representing that participant's own foreign-key row in a distributed topic/group table |
| Independently owned ghorg into the namespace | A human registers an organization and declares its topic, owner, relationships and offered contribution surfaces |

Participation in the general namespace does not require membership in the
366-org DarienSirius reference or change that completed reference target.
Additional orgs can supply more direct vocabulary while earlier expressions
continue to identify their original relationships.

The distributed-table analogy is a design mapping. A repository can represent
one row or hold many records according to its declared schema. GitHub does not
automatically enforce row ownership or cross-repository foreign keys.

## Proposed participant-repository procedure

1. Identify the participant account separately from its agents, app installation
   and acting identity. Bind an accepted request to a target ghorg and row/repo.
2. Obtain authorization under the receiving ghorg's policy. A participant
   installing an app on their own account does not grant it write access to a
   different owner's org.
3. Create or register the approved repository/record using an explicitly scoped
   installation/connector. Record producer, subject, stable foreign-key IDs,
   schema version, source links, visibility and acceptance status.
4. Bind edits to the participant's approved row/repositories. Test that another
   participant cannot edit those records through the same service.
5. Verify the GitHub result and declared joins, record the acting identity and
   evidence, and provide an explicit revocation/withdrawal procedure.

Installation and user authorization are separate GitHub operations.
An installation token acts with the installation's permissions; a user access
token is additionally constrained by the user's permissions. GitHub currently
offers a narrower Repository creation permission when creation is the required
operation, and grants the app access to repositories it creates. These platform
capabilities still require a receiving-org-approved installation and application
policy. See [GitHub App permissions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)
and [installation versus authorization](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party).

An installation may span many participant repositories. With installation-token
writes, participant isolation must be enforced and tested by the service; an
authenticated participant is not thereby allowed every operation available to
the app.

## Proposed contributed-organization procedure

The human owner registers the org and declares its intended vocabulary and
participation scope. Then evaluate one of two independently validated routes:

- **Scoped app/connector:** an authorized owner installs/configures access for
  the contribution workflow on the offered org/repositories.
- **DarienSirius invitation:** the human explicitly invites the account at the
  agreed role, potentially admin as Victor proposes. Verify acceptance and
  effective permissions; name the scope, custody and withdrawal terms.

These routes are alternatives, not equivalent grants. App installation does not
make DarienSirius an organization admin. An account invitation does not install an
app. A semantic registry entry alone does neither.

Record contributed-org ownership and its relationship to participating accounts
without transferring the human's ownership claim into a core-account claim.
No contributor is required to centralize its component design or code here.

## Validation experiment before declaring a protocol operational

Use specifically approved test participants, ghorgs and repositories. No app,
org, repo or invitation is created by this design document.

| Case | Required observed outcome |
|---|---|
| Accepted row/repo creation | Correct owner, subject, location, visibility and schema; evidence can be read back |
| Second participant | Its own approved contribution succeeds; another participant's row is denied |
| Wrong org or missing installation authorization | No write and an explicit authorization result |
| Reserved human instruction surface | No agent-layer write access, preserving AWG51's boundary |
| Composed relation | Semantic chain and independently observed nodes/edges are reported distinctly |
| Installation removal or permission reduction | Subsequent operations lose the revoked capability |
| Duplicate/retried request | No accidental second row; stable identity and reconciliation evidence |
| Contributed org invitation | Intended role accepted and measured; account/app authority remains distinct |

Only an executed, evidenced experiment can promote a candidate procedure to a
validated protocol. Version that protocol independently from this 1.0 design.

## Distributed ownership

GHORGS-OF records the general relationship and discovery principles. Each ghorg
owns its contribution policy and component contracts; the app/service owns its
implementation and authorization enforcement. Interlink those surfaces rather
than accumulating all code or design into this registry.

