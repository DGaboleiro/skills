---
name: qa-swarm
description: >
  Runs a complete, single-pass review of a pull request: every changed file is
  assigned to a reviewer up front, then independent reviewers (qa-team's
  evidence personas, the opinion-review pass) run in parallel over the full
  diff, with a router adding extra depth on risky hunks. One run is the whole
  review — it is not iterative and is not meant to be re-run for more findings.
  Reports to the terminal by default; posts inline GitHub comments and a sticky
  summary only when explicitly asked with --post. Works on any codebase, and
  sharpens considerably with a profile and a stack pack. This is the entry
  point for any orchestrated review — prefer it over calling the individual
  reviewers directly. Use when the user asks for "qa-swarm", "swarm review", or
  a multi-perspective review of a PR or diff. Accepts an optional PR number or
  base branch, plus --post or --init-profile.
---

# QA swarm: multi-perspective PR review

Scans the whole PR in one pass: assigns every changed file to at least one
reviewer, runs those reviewers independently and in parallel, merges what they
find, and reports the result. Each reviewer operates independently — none knows
about the others, which is what makes a convergent finding meaningful.

**One run is the entire review.** There are no rounds. If re-running this skill
on an unchanged PR produces findings the first run missed, that is a defect in
this skill, not a feature of running it twice.

**This is the entry point.** Orchestration — the router pass, the delegation
plan, cross-reviewer convergence, and synthesis — lives here. Invoking
`qa-team` or `opinion-review` directly skips all of it and gets you one
unrouted reviewer. Reach for a single reviewer only when you deliberately want
exactly that one lens.

## Configuration

Everything codebase-specific comes from `config/`, resolved collection-root
first, then `~/.claude/skills/qa-team/config/`, then
`~/.claude/skills/config/`. Read `config/README.md` for the layout and
`config/profiles/README.md` for the profile format and the detection table.

**The skill never refuses for lack of configuration.** With no profile and no
matching stack pack it detects what it can, runs the applicable lenses, and
states plainly what it could not establish. What it must never do is present a
shallow run as a complete one.

## Output modes — reporting is the default, posting is opt-in

**Report-only (default).** Run the whole orchestration and print the merged
findings to the terminal. Touch nothing on GitHub: no inline comments, no
summary comment, no review. This is the default because publishing is
outward-facing and hard to undo — PR comments notify people and outlive a
force-push — while a terminal report costs nothing to throw away.

**Posting (`--post`).** Everything above, then Step 5: inline comments plus the
upserted sticky summary.

Rules:

- `--post` must be **explicit** in the invocation, or requested in so many
  words ("post it", "put this on the PR"). Never infer it from context, and
  never escalate to it because the findings look important.
- Without a PR (diffing against the base branch), `--post` is meaningless —
  report and say so.
- **If the PR author is not the invoking user, confirm before posting even
  when `--post` was passed.** Adding an automated reviewer to someone else's PR
  is a decision about their review conversation. Report first, then ask.

In report-only mode, print what *would* have been posted — each finding with
its file, line, severity, reviewer tag, and body, plus the summary — so the
output is reviewable as-is and you can copy any finding into your own words.

**`--init-profile`.** A separate mode: do not review. Run Step 1 and Step 1b's
detection only, then write a draft `config/profiles/<repo>.md` from the
`_TEMPLATE.md`, filling in everything detection could establish and leaving the
rest empty. The draft **must** ship with `reviewed_by_human: false` and
`no_touch: []   # TODO`. Print the path, state which fields you filled and
which you could not, and say explicitly that `review-triage` stays read-only
until a person fills in the no-touch list and flips the flag. **Never set that
flag yourself** — the whole value of the gate is that a person read the list.
If a profile already exists, do not overwrite it: print a diff of what
detection would have written and let the user merge.

## The two reviewers, and why both

- **`qa-team`** — the **evidence** pass. Self-orchestrating: it resolves the
  profile and stack pack, classifies the changed files, and spawns the enabled
  specialist personas (`persistence`, `messaging`, `authorization`, `security`,
  `performance`, `test-coverage`, `spec-generality`), each of which must cite
  something read outside the diff. Slow, thorough, produces file-and-line
  proof. The roster is per-codebase: personas whose signals are absent do not
  run.
- **`opinion-review`** — the **opinion** pass. A reviewer over the whole diff:
  design, layering, Tell Don't Ask, naming, test mechanics, nits. Fast, broad,
  no external reads required.

When they collide on the same line, that is the design working — see
*Convergence* in Step 4.

> **The `security` persona is not a security audit.** It is detection-gated and
> deliberately narrow: secrets in the diff, untrusted input reaching an
> interpreter, new external surface, sensitive data in output. When it does not
> run — because the codebase shows no external surface or secret handling — the
> summary must say so rather than implying security was reviewed. For a real
> audit, run a dedicated security review.

## Bot identifier — REQUIRED on every posted comment

Every comment this skill posts to GitHub — inline review comments, review body,
top-level comments, thread replies, **every single one** — must begin with:

```markdown
> [!NOTE]
> 🤖 Automated comment by **QA Swarm** — not written by a human
```

Do not skip this under any circumstance. If the body is assembled in several
places, apply the header at the outermost point.

**Never attribute a comment to a person.** The opinion pass writes in a
configured voice, and that voice is what makes the comment readable — but the
reviewer tag is the *skill* name (`opinion-review`), never a human name, and
the header always states the comment is automated. A teammate must never be
left guessing whether a person wrote it.

**Never paste a credential into a comment.** If a reviewer finds a token, API
key, or password in the diff, the comment references `file:line` and says what
kind of secret it is. It does not reproduce the value — PR comments outlive
force-pushes.

## Workflow

### Step 1: Detect PR and gather diff

If `$ARGUMENTS` looks like a PR number or URL, use it. Otherwise:

```bash
gh pr view --json number,url,headRefName,baseRefName,headRefOid,title \
  --jq '{number, url, base: .baseRefName, head: .headRefOid, branch: .headRefName, title}'
```

Derive `owner/repo` by parsing the `url` field rather than a second API call.

If no PR exists, diff against the profile's `base`, or the repository's default
branch. In that case skip all PR commenting and output to the terminal only.

```bash
git diff <base>...HEAD --name-only
git diff <base>...HEAD
git log <base>...HEAD --oneline
```

Store: PR number, owner/repo, base branch, HEAD SHA, branch name, PR title,
changed-file list, full diff, commit log. The branch name and title matter —
`qa-team/test-coverage` extracts the ticket key from them.

### Step 1b: Resolve the profile and the stack pack

Resolve `config/profiles/<repo>.md` via the ladder above.

- **Profiled**: the profile supplies the base branch, module layout, persona
  roster, `contract_mode`, `issue_tracker`, `known_shapes`, and the stack pack
  to load. Its prose carries the known false positives — read it.
- **Unprofiled**: derive the base branch from the PR, run the detection table
  in `config/profiles/README.md`, and match a stack pack by its `## Signals`
  section. Never refuse; state the state of play in the summary.

Pass the resolved facts — profile or detected — and the stack pack to every
delegated reviewer.

### Step 2: Load reviewer bodies

Both reviewers live on disk. Resolve each local-first, in this order, stopping
at the first hit:

**`qa-team`**
1. `<this skill's parent dir>/qa-team/SKILL.md`
2. `~/.claude/skills/qa-team/SKILL.md`

If found, also read `references/personas.md` from the same directory.

**`opinion-review`**
1. `<this skill's parent dir>/opinion-review/SKILL.md`
2. `~/.claude/skills/opinion-review/SKILL.md`

If found, also read `voice.md` from the same directory.

Also load `config/failure-shapes.md` and the resolved stack pack.

Issue these loads in **parallel** (single message, multiple tool calls). The
router (Step 3c) has no body to load — it is a direct prompt.

If a reviewer's body is missing, warn the user, mark it unavailable, and let
the router route around it (see *Graceful degradation*).

### Step 3: Full-coverage review — every changed file gets a reviewer

**One run is the whole review.** A qa-swarm run scans the entire PR, once,
completely. There are no rounds, no phases, and no "the next run will catch the
rest". If a second run finds things the first missed, the first run was broken
— that is the failure this step exists to prevent.

Coverage is guaranteed **by construction, not by judgement**: every changed
file is assigned to at least one reviewer before any agent is dispatched, and
Step 4 refuses to report until every file has been accounted for. The router
still runs, but it no longer decides *whether* reviewers are dispatched — only
where extra depth is warranted on top of the guaranteed baseline.

Thoroughness beats cost here. A full scan of a large PR may take many minutes
and a dozen agents; that is the expected price, and it is cheaper than a missed
defect plus a re-run. Do not trim the plan to save tokens.

#### 3a. Build the coverage ledger — before dispatching anything

From the changed-file list, partition every file into review units and write
the ledger down explicitly. A file may appear in more than one unit; **no file
may appear in none.**

Assign by layer and kind, using the profile's `modules` map where there is one
and the detected layout otherwise. Where the codebase is not layered, collapse
`api`/`domain`/`infrastructure`/`application` into a single `source` unit
rather than inventing layers:

| Unit | Matches | Mandatory reviewers |
| --- | --- | --- |
| `api` | the boundary layer — routes, controllers, DTOs, converters, validation, error handlers | `opinion-review`, `qa-team` |
| `domain` | the core — models, services, validators, domain exceptions | `opinion-review`, `qa-team` |
| `infrastructure` | adapters — broker clients, datastore access, HTTP clients, config classes | `opinion-review`, `qa-team` |
| `application` | wiring, entry point, migrations, properties | `opinion-review`, `qa-team` |
| `source` | all production code, when the codebase is not layered | `opinion-review`, `qa-team` |
| `tests` | unit, integration, component, acceptance tests, feature files, step definitions | `opinion-review`, `qa-team/test-coverage` |
| `docs` | markdown, ADRs, generated specs | `opinion-review` |
| `config` | CI, policy files, build and dependency manifests, IaC | `opinion-review`, and `qa-team/security` when that persona is enabled |

State the ledger in the run log, and carry it into Step 4:

```
[qa-swarm] coverage ledger — 39 files across 6 units
[qa-swarm]   api(11) domain(6) application(1) tests(16) docs(4) config(1)
[qa-swarm]   unassigned: none
```

**If any changed file lands in no unit, that is a bug in this step** — widen a
unit or add one. Never drop a file because it looked uninteresting: generated
specs, policy files and docs have all carried real findings.

#### 3b. The guaranteed baseline — always dispatched, never optional

These run on **every** qa-swarm invocation, regardless of diff size, danger
grade, or what the router concludes:

1. **`opinion-review` over the FULL diff.** Not a file subset — the whole
   change. This is the broad design/layering/naming/test-mechanics pass and the
   single highest-yield reviewer in the roster. Scoping it narrowly is the most
   common way a run under-reports.
2. **`qa-team` over the FULL changed-file list**, with its persona roster
   resolved from the profile or detection. `qa-team` does its own routing
   internally and will skip personas whose signals are genuinely absent — that
   is correct. What is **not** acceptable is the orchestrator pre-narrowing its
   scope to a handful of files.

Only after both are dispatched does the router's plan add anything.

#### Model roster

**Resolve this ladder against the models the harness actually accepts for an
`Agent` before pinning any of them.** On the Claude runtime the ladder is
`haiku` → `sonnet` → `opus` → `fable`. If the caller passes a model-policy
override, take its ladder verbatim and ignore the names below, then map role
for role: entry reviewer at the bottom, default delegation target one step up,
next fallback above that, deepest escalation at the top.

- **Router (cheap, most PRs):** `haiku`, pinned explicitly. If unavailable,
  fall back to `sonnet`.
- **Delegation targets**, the router's choice — pick the least expensive that
  can cover the concern:
  - `sonnet` — the default target for both `qa-team` and `opinion-review`.
  - `opus` — when `sonnet` is unavailable, or for a `qa-team` delegation whose
    evidence chain spans several files and repositories (a contract resolution
    plus a schema comparison plus a call-site trace).
  - `fable` — final escalation: a delegation the cheaper tiers could not
    resolve with confidence, or a genuine disagreement between the two
    reviewers that needs a stronger read.

Note that `qa-team` spawns its own persona subagents on the model it is given,
so a `qa-team` delegation at `opus` is several `opus` agents, not one. Prefer
`sonnet` unless the evidence chain genuinely warrants more.

#### 3c. Router pass — runs alongside the baseline, not before it

Dispatch ONE router agent on the router model with the diff, the changed-file
list, the commit log, the branch name, and the PR title. Tell it:

- You are the sole first-pass reviewer. Review the full diff for correctness,
  bugs, and style. Read surrounding code context for each change (at least 50
  lines above and below) before judging.
- Assess the change's **danger/complexity** (blast radius): LOW / MEDIUM /
  HIGH / CRITICAL, using the rubric below.
- Propose **additional depth** on top of the baseline. A full-diff
  `opinion-review` pass and a full-scope `qa-team` pass are **already
  dispatched** and are not yours to decide on — do not propose them, and do not
  assume your grade can cancel them. Your plan adds *extra* reviewers for the
  hunks where the baseline is least likely to be sufficient: a deeper model on
  a gnarly evidence chain, a named persona on a specific risk, a second opinion
  on a finding you are unsure of.
- An empty plan is legitimate and simply means the baseline suffices. It never
  means "no review happens" — that is no longer possible.
- Return your findings as `STRUCTURED_FINDINGS`, then a `DELEGATION_PLAN`.

**Danger rubric.** The rubric is **derived from the codebase**, not applied
from a list. Take the risk classes from, in order of preference: the profile's
`no_touch` list and `known_shapes`, then the stack pack's procedures, then what
you can establish from the tree. State in the summary which risk classes you
used and where they came from.

Whatever the source, these generic lines raise blast radius and push toward
delegation:

- A change to how data is stored: a model or entity definition, an identity or
  equality implementation, a relationship declaration, a cascade or delete
  rule, a transaction boundary.
- A schema or migration change, or a schema and model changed together.
- A consumer or producer write path, a serializer or deserializer, an offset,
  consumer-group, queue, or topic setting.
- A contract artefact version bump, or any value that crosses a service
  boundary.
- An index mapping, projection, or size/bucket constant.
- An eviction, delete, or cleanup path.
- Concurrency: executors, threads, locks, caches, futures, async primitives.
- Production code changed with no test changed in the same diff.
- A diff larger than ~400 lines, or spanning many files with non-obvious
  cross-file effects.
- A HIGH or CRITICAL finding you want a stronger model to confirm.
- **A new endpoint**, on any codebase that enforces its own permissions — a new
  route, API path, or GraphQL mutation. The absence of a guard is the defect,
  so this trips even when the diff touches no auth file.
- **New external surface or secret handling**, where the `security` persona is
  enabled.

**A named-persona depth delegation is mandatory, whatever your own danger
grade, when the diff trips any objective line above.** This is *on top of* the
baseline, never instead of it. A LOW grade does not excuse it, because the
grade is the thing being checked: routers have graded large rewrites of
critical paths LOW with high confidence, on diffs carrying HIGH defects they
missed.

**Delegation plan format:**

```
DELEGATION_PLAN:
danger: <LOW|MEDIUM|HIGH|CRITICAL>
confidence: <HIGH|MEDIUM|LOW>
risk_classes_used: <where the rubric came from>
delegations:
- model: <sonnet|opus|fable> | reviewer: <qa-team|qa-team/persistence|qa-team/messaging|qa-team/authorization|qa-team/security|qa-team/performance|qa-team/test-coverage|qa-team/spec-generality|opinion-review|general> | scope: <file paths / hunks / "full"> | reason: <one line>
...
(empty list if the baseline suffices)
```

An empty list skips 3d only. The baseline from 3b still runs — there is no path
through this skill that reviews nothing, and no grade the router can return
that cancels a reviewer.

#### 3d. Depth pass

For each entry, dispatch the named reviewer on the chosen model, scoped to the
entry's `scope`. Dispatch these in the **same parallel batch as the two
baseline reviewers** (single message, multiple `Agent` calls) — the baseline
does not wait on the router's plan. Each reviewer is told it is the sole
reviewer for its scope — no mention of the other reviewers or the router.

Multi-pass is allowed and encouraged when a result suggests a different lens
would help. **Cap depth delegations at 4**, not counting the two baseline
reviewers, because a single `qa-team` delegation expands into several persona
agents of its own. A full scan of a large PR therefore runs roughly 8–14 agents
and takes several minutes. That is the intended cost, not a runaway.

#### Reviewer target 1: qa-team

Pass the full `qa-team` SKILL.md plus `references/personas.md`, the resolved
stack pack, `config/failure-shapes.md`, and the profile's `known_shapes` into
the agent prompt. Tell it:

- The diff is already gathered — do not run `git diff` or `gh pr diff`; your
  target is the diff supplied below. It still **must** read beyond the diff
  (schema, call sites, contract, ticket) — that is its entire purpose, and the
  supplied diff does not substitute for it.
- Supply the branch name and PR title so `test-coverage` can resolve the ticket
  key, and the profile's `issue_tracker` so it knows how.
- Do not ask clarifying questions. State assumptions in each finding's
  confidence line.
- Do not offer to fix anything. Your output becomes PR comments. End
  immediately after the structured findings block.
- **Baseline dispatch (3b): scope is the FULL changed-file list.** Say so
  explicitly — "review every changed file listed below". Do not hand it a
  subset. A depth dispatch (3d) restricts to that delegation's `scope`.

Tag findings `qa-team/<persona>`, or `qa-team/<a>+<b>` for findings it merged
internally.

**Narrow delegation:** when the router names a single persona
(`reviewer: qa-team/persistence`), pass the same material but tell it to run
that one persona inline with no sub-spawn. One agent, no nesting.

#### Reviewer target 2: opinion-review

Pass the full `opinion-review` SKILL.md and its `voice.md` into the agent
prompt, with the resolved stack pack and the diff (the **full** diff on a
baseline dispatch; scoped only on a depth dispatch). Tell it:

- Review in that voice and return structured findings with
  `reviewer: opinion-review`.
- Use its **delegated** output mode (`STRUCTURED_FINDINGS`), not its prose
  default — the skill documents both.
- It is the sole reviewer for this scope.

#### Reviewer output format

Every reviewer — router and delegation targets — must end its response with:

```
STRUCTURED_FINDINGS:
- file: <path> | line: <number or "general"> | severity: <CRITICAL|HIGH|MEDIUM|LOW|NIT> | reviewer: <tag> | body: <the review comment text>
...

OVERALL_SUMMARY:
<1 paragraph assessment>
```

With no findings:

```
STRUCTURED_FINDINGS:
(none)

OVERALL_SUMMARY:
<1 paragraph assessment>
```

### Step 4: Synthesise

Collect the router's findings and every reviewer's findings.

**Coverage assertion — do this first, and do not skip it.** Walk the Step 3a
ledger and confirm each unit was actually covered by a reviewer that returned.
A unit whose reviewer died, timed out, or returned an error is **not** covered,
and silence from it is not a clean bill of health.

```
[qa-swarm] coverage check — api ✓ domain ✓ application ✓ tests ✓ docs ✓ config ✓
[qa-swarm] uncovered units: none
```

If any unit is uncovered, **dispatch a replacement reviewer for it before
reporting**. Only if that also fails do you report it, and then it goes in the
summary as an explicit gap: "`infrastructure` (3 files) was not reviewed — the
agent failed twice." Never let an uncovered unit pass silently; a reader
counting findings will otherwise read zero findings as zero problems.

**Verify reviewer citations before trusting them.** Reviewers routinely emit
line numbers that do not exist in the file they name, and occasionally
attribute a finding to a file the PR never touched. Before a finding is posted:

- Check the anchor line exists in the post-change file.
- Check the finding sits on a line the PR **adds**, not merely a context line
  in a hunk. Build the added-line set from the diff (`+` lines only) — the
  anchorable set used for GitHub inline comments includes context lines and is
  therefore not a scope test.
- Spot-check any numeric claim (file counts, scenario counts, timings). These
  are wrong often enough to be worth one command.

Correct what is salvageable, drop what is not, and list the corrections in the
summary. A finding built on a citation you could not verify does not get
posted.

**Scope: anchor vs evidence vs remedy.** Three different things, only one of
which is an error:

- *Anchor* outside the PR's added lines → **fix or drop it.**
- *Evidence* outside the diff → correct and required; `qa-team` drops findings
  that cite nothing external.
- *Remedy* outside the PR — the fix lands in files this PR does not own, which
  is common on a stacked PR whose base is not the default branch → **keep the
  finding, mark it raised-not-blocking, and attribute it to the upstream
  ticket.** Apply this consistently: if one upstream-remedy finding is excluded
  on that reasoning, every other one must be too.

**Deduplication within this run.** Merge findings on the same file+line (within
5 lines) or clearly the same concern.

**Deduplication against what is already on the PR.** Before posting anything,
read the existing comments — this is what stops a re-run from posting the same
findings again:

```bash
gh api "repos/{owner}/{repo}/pulls/{pr}/comments" --paginate \
  --jq '.[] | {path, line, body: .body[0:300]}'
gh api "repos/{owner}/{repo}/issues/{pr}/comments" --paginate \
  --jq '.[] | {id, body: .body[0:300]}'
```

Also pull the review threads with their resolution state and replies
(`reviewThreads` via GraphQL, as in 5b).

**This filters THIS RUN'S new findings. It never touches what is already on the
PR.** "Drop" below means "do not post this finding", not "delete that comment".
Never delete, edit, resolve, or overwrite an existing comment or thread — the
only comment this skill ever rewrites is its own sticky summary (5b). Existing
threads belong to the author and to `review-triage`.

On a PR with no prior qa-swarm comments this step suppresses nothing, which is
the normal first-run case. It only has an effect on a re-run.

- **Do not post** a finding already posted by this skill, resolved or not. A
  resolved thread means it was dealt with; an open one means it is already
  visible, and posting it twice just splits the conversation.
- **Do not post** a finding whose disposition is recorded in a reply — accepted
  risk, fixed in a later commit, deferred to another ticket. Re-raising
  something the author already answered is the single most annoying failure
  mode this skill has, and it destroys trust in the rest of the run.
- **Do post** a finding that genuinely differs from a superficially similar
  one, and say in the body how it differs.
- **Do post** a finding whose underlying code has changed since the old comment
  — a resolved thread on a line the author has since rewritten is not evidence
  about the new code. Compare the anchor's current content, not just its file
  and line.

List the suppression count in the summary so the filtering is visible: a reader
must never mistake "suppressed as already reported" for "not found this time".

**Convergence — and the evidence asymmetry.** When `qa-team` and
`opinion-review` converge, they are not interchangeable halves. `qa-team`
brought the proof; `opinion-review` brought the phrasing and the design
argument. Merge them so the comment keeps **`qa-team`'s evidence lines and
`opinion-review`'s framing**, and raise confidence — a finding both an evidence
pass and an opinion pass reached independently is the highest-signal output
this skill produces. Tag it
`convergent: qa-team/<persona> + opinion-review`.

**Disagreement.** If one reviewer asserts something the other explicitly
contradicts, do not average them into a vague comment. Prefer the one with
external evidence. If the disagreement is substantive and unresolved, escalate
it as one `fable` delegation, or post it as a single finding stating both
positions.

**Verdict:**
- CRITICAL: any CRITICAL finding → overall CRITICAL
- HIGH: 2+ HIGH, or 1 HIGH + 2 MEDIUM → overall HIGH
- MEDIUM: 1 HIGH, or 3+ MEDIUM → overall MEDIUM
- LOW: only LOW/NIT/none → overall LOW

Map to verdict:
- ✅ **APPROVE** — LOW, no actionable findings
- 💬 **APPROVE WITH NITS** — MEDIUM, minor suggestions
- ⚠️ **REQUEST CHANGES** — HIGH, fixes needed before merge
- 🚫 **BLOCKED** — CRITICAL, blocking issues

**Cap inline comments at 30.** A full scan of a large PR legitimately produces
more than a narrow pass did; truncating lower would reintroduce exactly the
"run it again to find the rest" problem this design removes. If more than 30
survive, post the top 30 and list every withheld one — file, line, severity,
one-line summary — in the summary comment. Never truncate silently: a dropped
finding that is never mentioned reads as "reviewed and clean".

If you are withholding more than a handful, prefer dropping NITs over dropping
anything with a severity. Nits are the cheapest thing to lose.

### Step 5: Report, and post only if asked

**Default (no `--post`):** print the merged findings to the terminal — each
with file, line, severity, reviewer tag, and body — followed by the summary
block from 5b rendered as text. Then stop. Do not call any `gh api` write
endpoint. End by noting that nothing was posted and that `--post` would publish
it.

**With `--post`:** if no PR was detected, report and stop — there is nothing to
post to. If the PR author is not the invoking user (`gh api user --jq .login`),
print the report, state that the PR belongs to someone else, and ask before
publishing. Otherwise continue to 5a and 5b.

#### 5a: PR comments — one review body, findings anchored inline where possible

Post **one review** carrying the verdict summary in its body and every
diff-anchorable finding as an inline comment in the same call. Findings that
cannot anchor fall back to top-level comments.

**Inline is the default. Top-level is the fallback, not the norm.** An inline
comment creates a `PullRequestReviewThread`, which is what `review-triage` (and
the author's own resolve button) acts on. A top-level comment creates nothing
resolvable and will sit on the PR forever. Do not post the whole set top-level
because one finding could not anchor.

**The one real constraint:** an inline comment must anchor to a line present in
the PR's **diff hunks**. Anchoring outside them returns `422 Unprocessable
Entity` ("line must be part of the diff"). This genuinely bites `qa-team`
findings, because the evidence rule pushes those personas to cite files the PR
never touched.

So classify each finding before posting:

- **Anchor line is in the diff** → inline comment in the review's `comments[]`.
  Most findings land here: a finding is normally *about* a changed line, even
  when its supporting evidence lives elsewhere. Evidence citations belong in
  the body; they do not need to be the anchor.
- **Anchor line is not in the diff** (a stale doc, an unchanged caller, a
  codebase-wide observation, `line: general`) → top-level comment via
  `gh pr comment`.

Compute the anchorable set from the diff you already gathered in Step 1 rather
than probing the API — build the set of `(path, line)` pairs on added and
context lines of each hunk and test each finding against it. A 422 on one
comment rejects the **whole review call**, so never guess.

**Step 1: Post the review with its inline comments.**

`gh api -f` cannot express a nested `comments[]` array — use `--input` with a
JSON file:

```bash
SCRATCH="$(mktemp -d)"
cat > "$SCRATCH/qa-review.json" <<'JSON'
{
  "commit_id": "<HEAD_SHA>",
  "event": "COMMENT",
  "body": "<REVIEW_BODY>",
  "comments": [
    { "path": "<file>", "line": <line>, "side": "RIGHT", "body": "<finding body>" }
  ]
}
JSON
gh api "repos/$OWNER/$REPO/pulls/$PR/reviews" --method POST --input "$SCRATCH/qa-review.json"
```

`side: "RIGHT"` anchors to the post-change file, which is what you want for
added and modified lines. Use `"LEFT"` only when the finding is about a line
the PR **deleted**. For a multi-line finding, add `"start_line"` with `line` as
the end of the range.

If the call returns 422, do not retry the whole set blindly — find the
offending comment, move it to the top-level fallback, and repost.

**Every inline comment body carries the same bot header, reviewer tag, and
severity as a top-level one.** The header is not optional just because the
comment is inline.

**Step 1b: Post the non-anchorable findings as top-level comments**, using the
format below, and say in the summary how many went which way — a reader
counting threads should not conclude the rest were never reported.

The review body contains the verdict and key summary:

```markdown
> [!NOTE]
> 🤖 Automated comment by **QA Swarm** — not written by a human

## Verdict: <emoji> <VERDICT>

<1-2 sentences explaining the verdict>

### Key blockers
<top findings grouped by severity>

### Coverage
<profiled or detected, routed personas, findings withheld>

See individual findings in the comments below.
```

**Step 2: Body format — identical for inline and top-level findings.** Each
preserves the reviewer attribution tag and severity. For a top-level fallback
only:

```bash
gh pr comment $PR_NUMBER --body "$COMMENT_BODY"
```

Comment body format — **MUST include reviewer tag and severity**:

```markdown
> [!NOTE]
> 🤖 Automated comment by **QA Swarm** — not written by a human

**[<reviewer_tag>]** <severity emoji> <severity>

**<Finding title>**

<the finding body with details and fix>

**Location:** <file path and line number (if applicable)>
```

**Reviewer tags:**
- `[qa-team/messaging]` — evidence persona, with file:line evidence
- `[opinion-review]` — opinion pass: design, naming, test mechanics
- `[convergent: qa-team/messaging + opinion-review]` — both reviewers found it
  independently

**Severity emojis:** 🔴 CRITICAL, 🟠 HIGH, 🟡 MEDIUM, 🟢 LOW, ⚪ NIT

**A convergent finding, filled in.** Note what makes it worth posting: the
evidence pass supplied the cited mechanism, the opinion pass supplied the
framing, and the body walks the scenario rather than asserting a verdict.

```markdown
> [!NOTE]
> 🤖 Automated comment by **QA Swarm** — not written by a human

**[convergent: qa-team/messaging + opinion-review]** 🟠 HIGH

**Consumer replaces on receipt, but this publishes a delta**

The handler at `<consumer file>:<line>` overwrites the stored record with the
message body. This path publishes only the fields the request changed, so any
field the caller left out is cleared downstream on the next update.

Walk it: a record is created with `a`, `b`, `c` → a request updates only `a` →
this publishes `{a}` → the consumer replaces → `b` and `c` are gone, with no
error anywhere.

**Location:** `<publisher file>:<line>`

**Falsified if** the consumer merges rather than replaces — I read one handler
and it replaces; if there is a second one I missed, say so and I will drop
this.
```

**Why this approach:**
- Reviewer attribution is **not optional** — convergence is the highest-signal
  finding
- Inline anchoring makes each finding a resolvable thread, so `review-triage`
  and the author work through the same mechanism instead of two disjoint ones
- A finding sits on the line it is about, where the author is already reading
- The top-level fallback keeps out-of-diff evidence findings reportable rather
  than dropping them

#### 5b: Summary comment — one sticky comment per PR, upserted

qa-swarm maintains exactly **one** top-level summary comment per PR, marked
`<!-- qa-swarm-summary -->`. Re-runs **update it in place**. It always shows
the latest verdict; earlier rounds collapse into a `<details>` history block.

Find any existing summary:

```bash
gh api "repos/{owner}/{repo}/issues/{pr_number}/comments" --paginate \
  --jq '[.[] | select(.body | contains("<!-- qa-swarm-summary -->"))][0].id'
```

Body shape:

```markdown
<!-- qa-swarm-summary -->
> [!NOTE]
> 🤖 Automated comment by **QA Swarm** — not written by a human
>
> Full-coverage single-pass review: every changed file assigned to a reviewer, then qa-team evidence personas and the opinion-review pass run in parallel over the whole diff, with extra depth on risky hunks

## Verdict: <emoji> <VERDICT> <sub>(round <N> @ <short_sha>)</sub>

<1-2 sentences explaining the verdict>

### Key findings

<top findings grouped by severity — current round only>

### Convergence

<findings reached independently by both reviewers — highest confidence>

### Coverage

<Start with the coverage ledger from Step 3a, as a line per unit with its file
count and the reviewers that covered it, plus `uncovered: none` or the explicit
list. Then: whether the codebase was profiled or the roster came from
detection; which stack pack loaded, or that none did; which qa-team personas
were enabled, routed, skipped, or disabled and why — naming `security` and
`authorization` explicitly when they did not run; how many findings were
dropped for lack of evidence; how many were suppressed as already posted or
already dispositioned on this PR; the citation corrections applied; and any
findings withheld by the 30-comment cap. State which risk classes the danger
rubric was derived from.>

<Then one line stating the scan was complete: "All N changed files were
assigned to a reviewer and every unit returned." If that sentence is not true,
say what is uncovered instead — never omit the line.>

### Reviewer summaries

| Reviewer | Assessment |
| --- | --- |
| 🧭 router | <1 sentence + danger grade + what it delegated> |
<one row per reviewer that ran this round — omit rows for reviewers not delegated>

<details>
<summary>Previous rounds (<n>)</summary>

<one compact line per prior round: `round <N> @ <short_sha> — <verdict>: <1-line disposition>`.
When updating, derive these from the existing comment's current-verdict header
plus its own history block — the previous round's detail collapses to one line,
it is not carried verbatim.>

</details>

---
*Automated by QA Swarm — not a human review*
```

Update in place if an id was found, else create:

Write the body to a file first — shell variables do not persist between tool
calls, so use a literal path you chose rather than one set in an earlier
command:

```bash
# update
gh api "repos/{owner}/{repo}/issues/comments/{comment_id}" -X PATCH -F body=@<summary_path>
# create
gh pr comment {pr_number} --body-file <summary_path>
```

The inline comments from 5a are unaffected — they are threaded, per-finding,
and resolvable. Only the top-level summary is deduplicated.

The **Coverage** section is not optional. A summary that lists findings without
saying what was not examined invites the reader to assume full coverage.

### Graceful degradation

- **Router model unavailable or rejected by the harness:** run the router with
  no `model` pin (inheriting the session model) if the session is already on
  the cheapest tier; otherwise fall back to `sonnet`. The router still produces
  a delegation plan; only the cost of the first pass changes.
- **`qa-team` body or references not found:** skip it, warn the user, and let
  the router delegate the concern to `opinion-review` or cover it itself. If
  neither can safely cover a schema, contract, or consumer change, surface that
  as a HIGH finding noting the reviewer was unavailable — an unexamined
  persistence change is not a clean review.
- **`opinion-review` body not found:** skip it and let `qa-team` plus the
  router carry the review. Design and naming coverage degrades; correctness
  coverage does not.
- **`voice.md` missing:** `opinion-review` runs in a neutral register. Nothing
  else changes; do not mention it in the summary.
- **No matching stack pack:** all reviewers run stack-neutral. Say so in the
  Coverage section — findings will be fewer and shallower, and that is reduced
  coverage, not a clean review.
- **Issue tracker unavailable:** `qa-team/test-coverage` still runs on the
  tests and reports that it could not check requirement coverage. Do not
  present the review as having verified acceptance criteria.
- **Contract artefact unreadable:** `qa-team/messaging` reports contract
  findings at MEDIUM with LOW confidence, flagging the contract as unresolved.
- **No PR detected:** run the review, output to the terminal only. Offer to
  post if the user supplies a PR number.
- **Only the router available** (both reviewer bodies missing): post its
  findings, but this is a **degraded run, not a full scan**. Say so at the top
  of the summary, name the units that consequently got no specialist or design
  review, and do not present the verdict as a complete review.
- **Unprofiled codebase:** detect, delegate normally, and state it in the
  Coverage section. Never refuse.
- **A codebase the specialist lenses barely cover** (infrastructure-as-code,
  scripts, configuration repos): delegate to `opinion-review` and let `qa-team`
  report that its specialist lenses found no applicable signals. Do not present
  that as a clean review.

### Dependencies

- `qa-team` — evidence personas; loaded from disk (Step 2).
- `opinion-review` — opinion pass; loaded from disk (Step 2).
- `config/` — profiles, stack packs, and failure shapes. See
  `config/README.md`.
- `gh` CLI (`pr`, `api`), authenticated — GitHub only.
- `git` for the diff.
- Atlassian MCP — optional, and only when a profile sets `issue_tracker: jira`.
