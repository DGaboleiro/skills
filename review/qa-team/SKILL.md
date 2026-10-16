---
name: qa-team
description: >
  Evidence-based specialist review. Resolves the codebase's profile (or detects
  its stack), loads the matching stack pack and the repo's own review rules,
  classifies the changed files, then spawns the enabled persona subagents —
  persistence, messaging, authorization, security, performance, test-coverage,
  spec-generality — which read beyond the diff and must cite the schema, call
  site, contract, config, or ticket behind every finding. Works on any codebase:
  runs what it can establish and states what it could not. Use when the user
  asks for "qa-team", a "deep review", "hunt for bugs", or when qa-swarm
  delegates to it. Accepts an optional PR number, base branch, or single persona
  name as argument.
---

# QA team: evidence-based specialist review

qa-team is the **evidence pass**. It is the slow, tool-using half of a review:
it opens the model *and* the schema *and* the call sites, resolves the constant
against the contract artefact, reads the ticket, and reports what it found with
the file and line that proves it.

It is deliberately *not* an opinion reviewer. `opinion-review` is the fast
opinionated pass over the whole diff; qa-team is the one that goes and checks.
When the two collide on the same line, that is the system working — the
orchestrator merges them into a convergent finding, which carries higher
confidence than either alone.

## The evidence rule

**Every finding must cite at least one thing read outside the diff.**

A qa-team finding names the file and line of its proof: the schema column, the
caller that runs outside the transaction, the consumer that replaces rather
than merges, the contract constant, the acceptance criterion. "This looks
risky" is not a qa-team finding — that is the opinion pass's register, and
saying it here just duplicates them with less value.

**A finding with no external evidence is dropped in synthesis, not
downgraded.** This is the rule with teeth; without it the personas drift into
being five more opinion reviewers.

Each finding also carries a **falsifier** — the one thing that, if true, would
mean the finding is wrong ("falsified if this is only ever called inside the
transactional service method; I checked the three callers I found"). A persona
that cannot name its falsifier has not finished the work.

## Invocation modes

**Standalone** (`/qa-team`, or the user asks for a deep review): resolve the PR
or diff yourself, run the full workflow, print a report to the terminal.
Narrate each step in one line so the user can follow without watching raw tool
output.

**Delegated by `qa-swarm` (default)**: the caller has already gathered the diff
— skip Step 1's gathering and use what was supplied. Run the workflow and
return `STRUCTURED_FINDINGS`. Do not ask clarifying questions; state
assumptions in the finding's confidence line and proceed. Do not offer to fix
anything — the orchestrator turns findings into PR comments.

**Single persona** (`$ARGUMENTS` names one of the seven, or the caller
delegated `qa-team/<persona>`): skip classification entirely and run that one
persona inline, in this agent, with no sub-spawn. This is the escape hatch for
when the caller has already narrowed to specific files and wants one lens.
Return that persona's findings directly.

## Workflow

### Step 1: Gather the diff

If `$ARGUMENTS` looks like a PR number or URL, use it. Otherwise:

```bash
gh pr view --json number,url,headRefName,baseRefName,headRefOid,title \
  --jq '{number, url, base: .baseRefName, head: .headRefOid, branch: .headRefName, title}'
```

If no PR exists, diff against the profile's `base` (default branch otherwise).
Gather:

```bash
git diff <base>...HEAD --name-only
git diff <base>...HEAD
git log <base>...HEAD --oneline
```

### Step 1b: Resolve the profile and the stack pack

Get the repo name (`gh repo view --json name`) and resolve `<repo>.md` by
trying, in order: `config/profiles/` in this collection's root, then
`~/.claude/skills/qa-team/config/profiles/`, then
`~/.claude/skills/config/profiles/`. Read `config/profiles/README.md` alongside
it for the format, the tier rules, and the detection table.

**Profiled.** Take the persona roster, module layout, `contract_mode`, schema
and feature paths, `issue_tracker`, `known_shapes`, and `rule_docs` from it.
Read the profile's **prose** too — it carries the known false positives for
that codebase, which is the cheapest way to avoid the most likely wrong
finding.

**Unprofiled.** Establish everything from the codebase, and enable only the
personas whose signals are actually present, using the detection table in
`config/profiles/README.md`. `performance`, `test-coverage`, and
`spec-generality` always run; the rest gate on signals.

Either way, resolve the **stack pack**: the profile's `stack:` field, or the
pack whose `## Signals` section matches what detection found. Load
`config/stacks/<name>.md`. If nothing matches, run stack-neutral and say so.

Also establish the **module layout** by reading it, never by assuming — a
layering rule correct in one codebase is a false positive in another:

```bash
ls */pom.xml */package.json */go.mod 2>/dev/null || find . -maxdepth 2 \
  \( -name pom.xml -o -name package.json -o -name go.mod -o -name pyproject.toml \)
```

**Do not assume a domain module exists.** Some codebases have none and put
services in the infrastructure layer, where "business logic in the
infrastructure module" is not a finding. Some have two. When the domain module
is ambiguous, say so and report no layering findings at all.

State in the summary whether the codebase was profiled and which stack pack
loaded. An unprofiled run that reads like a profiled one is the failure the
profile mechanism exists to prevent.

### Step 2: Load the codebase's own review rules

The codebase owns its rules; this skill owns the detection procedures. Read the
profile's `rule_docs` list if there is one; otherwise try, in this order,
whichever exist:

1. `.github/copilot-instructions.md`
2. `.specify/memory/constitution.md` — architecture rules, dependency
   direction, ports and adapters, testing expectations, mock strategy, logging,
   metrics
3. `CLAUDE.md` / `AGENTS.md` — conventions and agent boundaries
4. `CONTRIBUTING.md` — where it states review or design rules rather than
   process

Extract the sections relevant to each routed persona and pass **those excerpts
only** into its prompt. Do not pass every document to every persona — that is
tens of kilobytes per agent for rules most of them will not use.

Findings must cite the rule they enforce, by source:
`violates constitution §3 "Tell Don't Ask"`. A finding that contradicts these
documents is wrong by definition — the team's agreed standard wins over the
persona's preference. If a persona believes a rule is itself mistaken, that is
a LOW finding addressed to the document, not a violation reported against the
PR.

If none exist, say so in the report and fall back to the persona detection
procedures alone. Do not invent rules to cite.

### Step 3: Classify and route

Route on the changed-file list — but only among the personas the profile or
detection **enabled** in Step 1b. A disabled persona never routes, however well
a path matches: routing `persistence` at a codebase with no datastore wastes an
agent and invites invented findings.

A file can trigger several enabled personas; a persona fires once for all its
files.

**Routing signals are patterns to match against the codebase's real directory
names, not literals.** Where the stack pack or the profile names real paths,
prefer those.

**`persistence`** — any of:
- a directory holding entities, models, documents, repositories, DAOs, or
  mappers for a datastore
- a migration or schema file
- the diff adds or moves a persistence annotation/decorator, a transaction
  boundary, a relationship declaration, a query, or touches an equality or
  hashing implementation on a stored type

**`messaging`** — any of:
- a directory or file for a broker, queue, consumer, producer, publisher,
  listener, subscriber, serializer, or deserializer
- configuration keys for a broker: topics, queues, offsets, consumer groups,
  acknowledgement modes
- a version change to the contract artefact dependency
- any enum, converter, or mapper on a path that crosses a service boundary

**`authorization`** (when enabled) — any of:
- guard, enforcer, policy, permission-evaluator, or middleware paths, or the
  factory/registry that resolves them
- the diff adds or changes an authorization annotation, decorator, or security
  configuration
- **a new endpoint** — a new route, a new path in an API document, a new
  GraphQL mutation. A new endpoint always routes here even when the diff
  touches no auth file: the absence of a guard is the finding.
- any query or mutation scoped by tenant, account, brand, or operator

**`security`** (when enabled) — any of:
- a new or widened externally-reachable route, CORS policy, listener binding,
  or ingress rule
- authentication, token, session, hashing, or crypto code
- a new external input reaching query construction, command execution,
  template rendering, deserialization, or path resolution
- any change to committed configuration, secret handling, or `.env` files
- a dependency addition or version bump

**`performance`** — any of:
- everything `persistence` and `messaging` matched (they share targets)
- a service or handler in the domain layer
- the diff introduces a bulk read/write, a stream over datastore results, or a
  loop containing a datastore or network call
- concurrency constructs: executors, threads, futures, async primitives, caches
- a size or limit constant (`MAX_*`, page sizes, bucket counts)

**`test-coverage`** — any of:
- any test, spec, or feature file
- **production code changed and no test file changed in the same diff** — this
  is the most important trigger, not an afterthought

**`spec-generality`** — any of:
- a new interface, abstract type, or protocol
- a new type named for a role rather than a thing (`*Provider`, `*Factory`,
  `*Strategy`, `*Handler`, `*Resolver`, `*Validator`)
- a new enum with fewer than two used constants
- a boolean or enum parameter added to an existing signature
- a new package or module

Log the routing decision, **and log what you did not route and why**. Silent
non-routing reads as "covered" when it was not:

```
[qa-team] profiled — config/profiles/my-service.md · stack pack jvm-spring
[qa-team] routed: persistence (4 files), messaging (2 files), test-coverage (no test changes)
[qa-team] skipped: performance (no query/collection/async changes), spec-generality (no new abstractions)
[qa-team] disabled by profile: authorization, security
```

An unprofiled run logs the detection signal alongside each enabled persona, so
the reader can judge whether the roster was right:

```
[qa-team] unprofiled — roster from detection, stack pack jvm-spring (spring-boot + jakarta.persistence)
[qa-team] enabled: persistence (JPA), messaging (broker client), performance, test-coverage, spec-generality
[qa-team] disabled: authorization (no guard/enforcer/policy classes found), security (no external surface or secret handling)
[qa-team] contract_mode: openapi — contract-constant checks not applicable
[qa-team] issue_tracker: none — requirement coverage not checked
```

### Step 4: Dispatch the routed personas in parallel

Spawn one agent per routed persona, in a single message so they run
concurrently. Each is told it is the **sole reviewer for its lens** — no
mention of the other personas, the orchestrator, or the opinion pass.
Independence is what makes a convergent finding meaningful.

Each persona prompt carries:

1. The persona brief and detection procedure from `references/personas.md`
2. **The stack pack's section for that persona**, stated as *sharpening* the
   generic procedure rather than replacing it: where both cover a check, the
   pack's concrete version wins; a check the pack is silent on still runs in
   its generic form
3. The relevant rule excerpts from Step 2, with their source labels
4. The shared checklist (below)
5. `config/failure-shapes.md`, plus the profile's `known_shapes` if there are
   any. State clearly that a shape is a pattern to look for, **not a finding** —
   the persona must establish the pattern in *this* diff with its own citation
6. The resolved profile facts: module layout, `contract_mode` and its source,
   schema and feature paths, `issue_tracker`, and whether the codebase is
   profiled
7. The diff, the changed-file list, and the branch name and PR title
8. The evidence rule and the output format

Tell every persona explicitly: **read beyond the diff.** Open the schema, the
callers, the consumer, the contract, the existing test. A persona that only
read the diff has not done its job and should say so rather than guess.

### Step 5: Synthesise within domain

This step is why qa-team self-orchestrates rather than letting the caller
dispatch the personas flat — it has the domain context to merge findings a
generic file+line dedup would post twice.

1. **Drop unevidenced findings.** No external citation, no finding. Count them
   and report the count so the drop is visible.
2. **Merge in-domain duplicates.** `persistence` reporting "the entity is
   fetched three times in this flow" and `performance` reporting "N+1 on the
   lookup" are frequently one finding. Merge them, keep the strongest evidence
   from each, and tag both personas.
3. **Resolve contradictions.** When two personas disagree, prefer the one with
   the stronger evidence and note the disagreement in the body. Do not average
   them into a vague finding.
4. **Rank** by severity, then by blast radius.
5. **Cap at 12 findings.** If more survive, keep the top 12 and state the
   number withheld with a one-line summary of what they were. A withheld
   finding that is never mentioned is a silent cap.

### Step 6: Output

**Standalone:** print the findings grouped by persona, most severe first, each
with its evidence and falsifier. End with the routing log and the drop count.

**Delegated:** return exactly this and nothing after it:

```
STRUCTURED_FINDINGS:
- file: <path> | line: <number or "general"> | severity: <CRITICAL|HIGH|MEDIUM|LOW|NIT> | reviewer: qa-team/<persona> | body: <finding>

OVERALL_SUMMARY:
<1 paragraph: whether the codebase was profiled and which stack pack loaded,
what was routed, what was skipped or disabled and why, what was dropped for
lack of evidence, and the overall risk read>
```

With no findings:

```
STRUCTURED_FINDINGS:
(none)

OVERALL_SUMMARY:
<what ran, what it checked, and why it is satisfied>
```

The `body` field carries the evidence inline — the orchestrator's contract has
no `evidence` field and does not need one. Shape each body as:

```
<the finding, one or two sentences>

Evidence: <file:line and what it shows> · <second citation if any>
Rule: <source §section> (omit when the finding is a plain defect, not a rule violation)
Confidence: <HIGH|MEDIUM|LOW> — falsified if <the one thing that would make this wrong>
```

Convergent findings merged in Step 5 use
`reviewer: qa-team/persistence+performance`.

## Shared checklist — every persona applies this

Two cross-cutting checks, folded into every persona rather than given their own
agent because their findings are mostly LOW and always tied to a specific
change:

**Diagnosable at 3am.** For every failure path the diff introduces or touches:
does the log line carry the identifier needed to act on it? Is there a metric
for the failure, not just for the success? A log that says something failed
without saying *which* entity failed is a finding — an aggregate signal with no
detail is visible and unactionable. Follow the codebase's existing metric and
log-field naming conventions exactly, and cite a neighbouring example.

**No credentials or environment-specific values in committed config.** A key,
password, token, or a developer's local override committed to configuration is
a finding regardless of severity elsewhere. Cite `file:line` and say what kind
of value it is — **never reproduce the value itself.** Keys get rotated and
deleted; local overrides break everyone else's setup.

## Severity

Severity reflects blast radius, not how interesting the finding is.

- **CRITICAL** — data loss or corruption on a normal path; an orphan-record or
  hidden-delete shape; a contract break that silently drops consumer state; an
  unguarded endpoint exposing another tenant's data; a committed secret.
- **HIGH** — a defect reachable in production: a wrong query result, a failure
  outside its loading or transaction boundary, a contract constant mismatch, an
  unlogged failure in a flow that matters, idempotency lost under redelivery.
- **MEDIUM** — an unbounded read or write, N+1, a missing test on new
  behaviour, an acceptance criterion with no scenario, a rule violation with no
  present-day failure mode.
- **LOW** — observability polish, config-over-constant, a naming or doc issue
  with evidence behind it.
- **NIT** — qa-team should rarely emit these. Nits are the opinion pass's
  territory and do not justify an evidence pass. If a persona's only findings
  are nits, it should return `(none)`.

## Graceful degradation

- **No PR detected:** diff against the base branch, run everything, report to
  the terminal, skip anything needing a PR number.
- **No profile:** run detection. Never refuse. State that the codebase is
  unprofiled, the detected roster with its signals, and what could not be
  established.
- **No matching stack pack:** run the stack-neutral procedures and say so in
  the summary. Findings will be fewer and shallower; present that as reduced
  coverage, not as a clean review.
- **Rule docs missing:** proceed on detection procedures alone and say so. Do
  not invent rules to cite.
- **Issue tracker unavailable or no ticket key resolvable:** `test-coverage`
  still runs on the tests and the diff, and states in its summary that it could
  not check requirement coverage. It must not guess acceptance criteria.
- **Contract artefact unreadable:** `messaging` reports contract findings at
  MEDIUM with confidence LOW, flagging that the contract was not resolved,
  rather than asserting a mismatch it could not verify.
- **A persona agent fails or returns nothing:** report it as skipped with the
  reason. Never silently present a partial run as complete.
- **Single-persona mode with an unknown name:** list the seven valid personas
  and stop. If the named persona is *disabled* for this codebase, run it anyway
  — an explicit request overrides the roster — but say in the summary that it
  was disabled and why, so a null result is not mistaken for a clean one.
- **A codebase no stack pack and few signals cover** (infrastructure-as-code,
  scripts, configuration repos): typically only `performance`,
  `test-coverage`, `spec-generality` and sometimes `security` enable, and most
  of their procedures will find nothing applicable. Say that the specialist
  lenses had no applicable signals — do not present it as a clean review. The
  opinion pass is the useful reviewer there.

## References

- `config/profiles/README.md` — tier rules, profile format, detection table,
  and the `review-triage` write gate.
- `config/profiles/<repo>.md` — per-codebase roster, module layout, paths,
  no-touch list, known false positives, and accumulated `known_shapes`.
- `config/stacks/<name>.md` — concrete detection procedures for one technology
  stack. Selected by the profile's `stack:` field or by signal matching.
- `config/failure-shapes.md` — transferable failure shapes, stack-neutral.
- `references/personas.md` — the seven persona briefs and their stack-neutral
  detection procedures.

## Dependencies

- `gh` CLI, authenticated — GitHub only.
- `git` for the diff.
- Atlassian MCP — optional, and only when a profile sets `issue_tracker: jira`.
