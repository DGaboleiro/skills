# Repo profiles

A profile records what is true about one codebase so the skills stop guessing.
Nothing here is required — the skills detect what they can and say what they
could not establish — but a profile is what turns a decent review into a sharp
one, and it is the only thing that lets `review-triage` write.

## Tiers

**Detected (no profile).** The default on any codebase. The skills read the
dependency manifest and the file tree, enable the personas whose signals are
actually present, load a stack pack if one matches, and run. Every summary
states which personas were enabled on which signal and which were skipped.

**Profiled.** A `<repo>.md` exists. Its facts override detection, its
`known_shapes` are passed to the personas, and its prose (known false
positives, local conventions) is read too — that prose is the cheapest way to
stop the most likely wrong finding.

**Profiled and human-reviewed.** The profile additionally sets
`reviewed_by_human: true` and carries a filled-in `no_touch` list. Only then
may `review-triage` apply fixes, push commits, reply in threads and resolve
them.

## The write gate — why it exists

`qa-swarm`, `qa-team` and `opinion-review` only read. Degrading on an
unfamiliar codebase costs a missed finding, so they always run.

`review-triage` edits code and pushes commits. What stands between its autonomy
ladder and the defect classes that actually reach production is the `no_touch`
list, and that list cannot be derived reliably from an unfamiliar codebase.
So on anything without a human-reviewed profile it runs **read-only**:
classify every thread, report everything, fix nothing, resolve nothing, reply
nothing, push nothing.

`--init-profile` writes a draft profile, and a draft **does not** unlock write
mode. The draft ships with `reviewed_by_human: false` and
`no_touch: [] # TODO`. Setting that flag is a deliberate act by a person who
has read the list. That is the point of the gate; do not have an agent flip it.

## Where profiles live

Resolved in this order, first hit wins. The repo name comes from
`gh repo view --json name`.

1. `<collection root>/config/profiles/<repo>.md`
2. `~/.claude/skills/qa-team/config/profiles/<repo>.md`
3. `~/.claude/skills/config/profiles/<repo>.md`

## Profile format

A fenced `yaml` block, then prose for anything that needs explaining. Skills
read the block; the prose is for humans and is passed to the personas as
context. Every field is optional — omit what you do not know rather than
guessing, because a wrong field is worse than a missing one.

```yaml
repo: my-service
base: main
forge: github                  # github only, today

stack: jvm-spring              # config/stacks/<name>.md; omit or `none` for
                               # stack-neutral procedures only

modules:                       # so layering findings are judged correctly
  api: my-api                  # omit any layer the codebase does not have
  domain: my-core
  infrastructure: my-infrastructure
  application: my-application
  tests: my-component-tests

personas:                      # on | off | auto  (auto = enable on detection)
  persistence: on
  messaging: on
  authorization: auto
  security: auto
  performance: on
  test-coverage: on
  spec-generality: on

persistence_tech: [relational, orm, migrations]
messaging_tech: [event-broker]
contract_mode: proto           # proto | openapi | graphql | none
contract_source: <repo or path holding the contract artefacts>
schema_path: <path to the authoritative schema/migration file>
feature_paths:
  - <path to acceptance/feature tests>

issue_tracker: jira            # jira | github-issues | none
ticket_pattern: "[A-Z]+-[0-9]+"

rule_docs:                     # the codebase's own review rules, in priority
  - .github/copilot-instructions.md
  - CLAUDE.md

reviewed_by_human: false       # review-triage write gate — see above
no_touch:                      # review-triage never auto-fixes these
  - glob: "**/entities/**"
  - glob: "**/migrations/*.sql"
  - annotation: []
  - symbol: []

bot_trust:                     # review-triage weighting, per bot author
  Copilot:
    mechanical: reliable       # unused import, dead code, typo, missing final
    validation: verify         # annotation/validation gaps — do it and say so
    defect-claim: surface      # concrete mechanism — defer with it quoted
    architecture: distrust     # layering/naming/"consider extracting"

known_shapes:                  # failures actually caught in THIS codebase
  - shape: <how to recognise it in a new diff>
    cost: <what it breaks if it ships>
    detect: <the procedure, naming the file to open>
```

### `known_shapes` — the field that compounds

Every time a review catches something real in a codebase, write the shape here.
It costs three lines and it is the difference between a reviewer that restates
the diff and one that recognises the bug it saw six months ago. Keep the entry
stack-neutral in its wording and concrete in its `detect` step: name the file
to open, not "check carefully".

Do not put codebase-specific shapes in `config/failure-shapes.md` — that file
is shared across every codebase and stays transferable.

## Detection table — used when a persona is `auto` or there is no profile

Read the dependency manifest and the file tree. Do not infer from the repo
name.

| Persona | Enable when |
| --- | --- |
| `persistence` | an ORM/ODM dependency or model-definition convention is present (entity/model/document classes, a migrations directory, a schema file), or the codebase talks to a datastore directly |
| `messaging` | a broker or queue client dependency, or consumer/producer/listener/handler classes bound to a topic or queue |
| `authorization` | the codebase enforces its own permissions: guard/enforcer/policy/permission-evaluator classes, route-level authorization decorators or annotations, or an authorization framework dependency |
| `security` | externally reachable surface or secret handling: public route definitions on an internet-facing service, authentication or token/crypto code, credential or `.env` handling, or infrastructure-as-code declaring ingress |
| `performance` | always |
| `test-coverage` | always; the requirement-coverage step runs only when `issue_tracker` is set and a ticket key resolves |
| `spec-generality` | always |

`contract_mode` detection, in order: any schema-first IDL artefact
(`*.proto` and similar) → `proto`; a GraphQL schema file → `graphql`; an
OpenAPI/Swagger document → `openapi`; otherwise `none`.

`modules` detection: the directories containing a build manifest, package
manifest, or module descriptor. **Do not assume a domain module exists.** Some
codebases have none and put services in the infrastructure layer — there,
"business logic in the infrastructure module" is not a finding. Some have two.
When the domain module is ambiguous, say so and report no layering findings at
all.

## Reporting obligation

An unprofiled or partially-detected run must state, in its summary:

- which personas were enabled and on what detected signal
- which were skipped or disabled, and why
- whether a stack pack was loaded, and which
- that the codebase is unprofiled, so the no-touch list is not in force and
  `review-triage` ran read-only

A detected run that reads like a profiled run is the failure this file exists
to prevent.
