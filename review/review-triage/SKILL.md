---
name: review-triage
description: >
  Triages the review conversation on one of your own PRs: runs qa-swarm when
  there are substantive changes, classifies every unresolved thread (qa-swarm,
  bot reviewers, and human) as actionable / nit / ambiguous, applies the clear
  single-file fixes through an autonomy ladder with a hard no-touch list,
  replies to each automated thread with its disposition before resolving it,
  and defers any thread with human participation. It never replies to a thread
  a human has participated in — those responses always come from you. Refuses
  to run on a PR you did not author, and runs read-only on any codebase without
  a human-reviewed profile. Use when the user says "/review-triage", "triage
  the review comments", "deal with the bot comments", or "address the review
  feedback". Accepts an optional PR number or URL as argument.
---

# Review triage

Triages the review threads on a PR you authored. Runs qa-swarm when warranted,
classifies every unresolved thread, applies fixes that pass the autonomy
ladder, records the disposition in-thread, and defers everything else to you.

On most repositories the workload is dominated by **automated reviewers** —
GitHub Copilot and equivalents routinely leave more inline comments than any
human reviewer. This skill is built around that: the bulk of its work is
judging machine feedback so you only read what needs a person.

## Replies — on automated threads only

**Every thread this skill resolves gets a reply stating why, posted before the
resolve.** A resolved thread with no reply is indistinguishable from one
dismissed without being read: the next person to open the PR — or the next run
of this skill — cannot tell whether the finding was judged, fixed, or ignored.
The run report is a terminal artefact nobody reading the PR in a week will ever
see. The thread is where the reasoning has to live.

**This skill never replies to a thread a human has participated in.** That rule
is absolute. A human in the thread means defer: no fix, no resolve, no reply.
Responses to people come from you, in your own words.

Every reply this skill posts carries this header, so nobody has to guess
whether a person wrote it:

```markdown
> [!NOTE]
> 🤖 Automated comment by **review-triage** — not written by a human
```

Where the disposition came from the author rather than from the ladder — the
author waved a finding off as accepted risk, or chose between two fixes — say
so in the body (**"accepted risk (author's call)"**). The header marks *who
typed it*; that line marks *whose judgement it was*. Never drop the header to
make a reply read as the author's: the author's account posting an agent's
words is exactly the ambiguity the header exists to remove.

Keep replies short — two or three sentences. The disposition, the reason, and a
commit SHA or a link if there is one.

## Author gate — your PRs only

Before anything else, confirm you authored the PR:

```bash
gh pr view <pr> --json author,number,url --jq '.author.login'
```

If the author is not the authenticated user (`gh api user --jq .login`), **stop
and print why**. Resolving a bot thread on your own PR is triaging your own
feedback. Doing it on a teammate's PR decides for them, and may close feedback
they have not read. There is no override flag — run it on your own PRs.

## Profile gate — read-only without a human-reviewed profile

Resolve `config/profiles/<repo>.md` via the ladder in
`config/profiles/README.md`.

**Write mode** requires all three:

1. a profile exists for this repository,
2. it sets `reviewed_by_human: true`,
3. its `no_touch` list is non-empty.

Anything else — no profile, a draft written by `--init-profile`, or a profile
whose no-touch list is still `[]` — puts this skill in **read-only mode**:
classify every thread, report everything, and **fix nothing, resolve nothing,
reply nothing, push nothing.** Also invoke qa-swarm *without* `--post` in
Step 2 — read-only means no new comments either, so its findings come back as a
report rather than as threads on the PR. Replies are part of what read-only
withholds: a reply asserts a disposition, and the disposition is what this mode
declines to reach.

This is the one place in the collection where "run what's possible" does not
mean "do everything you can". The other skills only read, so degrading costs a
missed finding. This skill edits code and pushes commits, and the no-touch list
is what stands between the autonomy ladder and the defect classes that actually
reach production. That list cannot be derived reliably from an unfamiliar
codebase — so on an unfamiliar codebase, the analysis is what's possible and
the mutation is not.

Say so plainly at the top of the run and in the report:

```
[triage] no human-reviewed profile for my-service — read-only mode, no fixes, replies or resolves
```

Promoting a repository to write mode means a **person** filling in that
`no_touch` list and setting the flag. `/qa-swarm --init-profile` will draft
everything else for you, but it leaves both of those alone on purpose. Do not
fill them in on the user's behalf, and do not ask an agent to.

## Narration — keep the user in the loop

Before every step, emit one terse present-tense line so the user can follow
without watching raw tool output.

Format: `[triage] <step> — <what and why>`

```
[triage] step 1 — PR #219 on my-service, author confirmed, base main
[triage] step 2 — diff since a1b2c3d touches src/, running qa-swarm
[triage] step 2 — skip qa-swarm, only *.md changes since a1b2c3d
[triage] step 3 — 14 unresolved threads: 11 Copilot, 2 qa-swarm, 1 human
[triage] step 4 — applying fix for thread #42 (remove unused import, OrderService)
[triage] step 4 — deferred thread #48: relationship annotation change, on the no-touch list
```

Narrate mid-step when a sub-action could take more than a few seconds (a
qa-swarm run, a push). A silent 30-second gap is the failure mode — err toward
more lines.

## Workflow

### Step 1: Resolve PR, author gate, diff baseline

If `$ARGUMENTS` looks like a PR number or URL, use it. Otherwise resolve
everything in one call, deriving `owner/repo` from the `url` field rather than
a second API call:

```bash
gh pr view --json number,url,author,headRefName,baseRefName,headRefOid,state \
  --jq '{number, url, author: .author.login, base: .baseRefName, head: .headRefOid, state}'
```

Record: PR number, owner/repo, author, base branch, HEAD SHA, state. If the
state is `MERGED` or `CLOSED`, there is nothing to triage — print that and
stop. Apply the author gate now, then the profile gate.

`qa_swarm_marker_sha` is your own per-run state: `null` on the first pass, then
the HEAD you last ran qa-swarm at on subsequent passes within a `/loop`.

### Step 2: Run qa-swarm when warranted

Run qa-swarm when **either**:

- `qa_swarm_marker_sha` is `null` (first iteration), **or**
- HEAD != `qa_swarm_marker_sha` **and** the diff `qa_swarm_marker_sha..HEAD`
  touches at least one non-doc file (anything other than `*.md`, `*.txt`, or
  pure whitespace).

In **write mode**, invoke it from disk with `--post` —
`Skill("qa-swarm", args="<pr_number> --post")`. The flag is required there:
qa-swarm reports to the terminal by default, and this skill's whole job is to
triage the *threads* it creates, so a report-only run would leave nothing to
triage. Posting is appropriate in this context because the author gate has
already established the PR is yours.

In **read-only mode**, invoke it **without** `--post` and treat its terminal
report as findings to list, not as threads to triage.

If the skill is not installed, read `qa-swarm/SKILL.md` from this collection
and follow it inline. After it completes, set `qa_swarm_marker_sha = HEAD_SHA`.

If skipping, log `qa-swarm: skip (no substantive changes since <sha>)`.

The non-doc-files rule is firm. To skip qa-swarm despite qualifying changes
(e.g. the new commits only address prior findings), use `AskUserQuestion` to
confirm first. Do not silently override — a quiet skip hides a judgement call
you may want to challenge. "Review fatigue" is not sufficient grounds.

### Step 3: Fetch unresolved threads

Filter to unresolved, non-outdated threads and trim each body to 1500 chars at
the jq layer. Bot reviews can be long, and pulling full bodies every poll is
the single biggest context cost of this loop. Bots put their substance in the
first few hundred characters, so the head is enough to classify; refetch the
full body only for the one thread you are about to action.

```bash
gh api graphql -f query='
  query($owner:String!, $repo:String!, $num:Int!) {
    repository(owner:$owner, name:$repo) {
      pullRequest(number:$num) {
        reviewThreads(first:100) {
          nodes {
            id
            isResolved
            isOutdated
            comments(first:20) {
              nodes {
                databaseId
                author { login __typename }
                body
                path
                line
              }
            }
          }
        }
      }
    }
  }' -F owner=<owner> -F repo=<repo> -F num=<pr_number> \
  | jq '[
      .data.repository.pullRequest.reviewThreads.nodes[]
      | select(.isResolved == false and .isOutdated == false)
      | {
          id,
          path: .comments.nodes[0].path,
          line: .comments.nodes[0].line,
          author_login: .comments.nodes[0].author.login,
          author_type: .comments.nodes[0].author.__typename,
          first_comment_id: .comments.nodes[0].databaseId,
          body_head: (.comments.nodes[0].body[:1500]),
          body_truncated: ((.comments.nodes[0].body | length) > 1500),
          reply_count: ((.comments.nodes | length) - 1),
          participants: ([.comments.nodes[]
            | {login: .author.login, type: .author.__typename,
               automated: (.body[:200] | contains("🤖 Automated comment by"))}]
            | unique)
        }
    ]'
```

#### Also fetch the top-level comments — `reviewThreads` does not return them

`reviewThreads` returns **inline** threads only. qa-swarm posts any finding it
could not anchor to a diff hunk as a **top-level comment** instead, and its
sticky summary is one too. A run that queries only `reviewThreads` will report
"0 unresolved" while real HIGH findings sit unread on the PR — this happens,
and the counts look clean when it does.

```bash
gh api "repos/<owner>/<repo>/issues/<pr_number>/comments" --paginate \
  --jq '.[] | {id, author: .user.login, created: .created_at,
               len: (.body|length), head: (.body[:300])}'
gh api "repos/<owner>/<repo>/pulls/<pr_number>/reviews" --paginate \
  --jq '.[] | select(.body != "") | {id, author: .user.login, state,
               len: (.body|length), head: (.body[:300])}'
```

Classify these with the same rules — most will be protocol noise, and the
qa-swarm verdict bodies are summaries rather than findings. But a top-level
comment carrying a `[qa-team/...]` tag and a severity **is a finding** and must
land in a bucket like any other.

Two differences in handling:

- **They cannot be resolved.** There is no thread, so there is no resolve
  mutation and no state to close. They stay visible on the PR permanently.
- **Reply on the PR, not in-thread.** `gh pr comment` with a permalink to the
  comment being answered, since GitHub gives issue comments no threading.

Report them under their own heading so nobody reads a clean thread count as a
clean PR.

### Step 4: Classify and handle every thread

**Nothing is silently skipped.** Each thread ends in exactly one bucket:
resolved, actioned, promoted, deferred, or ignored-as-noise. The counts must
reconcile in Step 5.

#### Classify the participants first

A comment is **automated** if either:

- its author type is `Bot` — this covers `Copilot`, `github-actions[bot]`,
  `dependabot[bot]`, and any CI or deployment bot; **or**
- its body carries the `🤖 Automated comment by` header. This is the
  load-bearing check for **our own** comments: qa-swarm and prior review-triage
  runs post through your account and are typed `User`, so the header — not the
  account — marks them automated.

**Protocol noise — ignore entirely.** CI, deployment and status bots post build
state, not review feedback. Never triage, fix, resolve, or count them as review
threads. Same for a dependency-bot status comment. If you cannot tell whether a
bot is a reviewer or a status reporter, read one of its comments: a finding
points at a line and proposes a change; a status reports an outcome.

**Human participation makes the whole thread human.** Classify every comment in
a thread, not just the first. If **any** participant is a real person — whether
they opened the thread or replied in it — the thread is human: defer it. No
fix, no resolve, no reply, whatever the first comment's author was. A human
replying in a bot thread has joined the conversation, and responses to humans
come from you. **If you cannot confidently classify a participant, treat them
as human and defer.**

#### Handle the automated threads

For each all-automated thread, classify the body:

- **Actionable & clear** — a concrete single-file fix, scope tight and
  unambiguous, and it passes the autonomy ladder below.
- **NIT / non-actionable** — style-only, speculative, duplicate, or already
  addressed.
- **Ambiguous** — architectural judgement, broad scope, or needs a design
  decision.

Then:

- **Actionable:** apply with `Edit`/`Write`, `git add`, commit as
  `fix: address <reviewer> <short description>`, `git push`, then reply with
  the commit SHA and what changed, then resolve. If `body_truncated`, refetch
  the full body first so the fix is not based on a clipped suggestion. If the
  ladder put this in *do it and say so*, the reply carries the alternative you
  did not take, not just the report.
- **NIT:** reply with the one-line reason ("intentional — <reason>" / "out of
  scope — follow-up" / "disagree — <reason>" / "duplicate — superseded by
  <link>"), then resolve.
- **Ambiguous:** run it through the autonomy ladder. If the ladder promotes it,
  act, reply, and resolve, counting it as `promoted`. Only a genuine
  stop-and-ask stays unresolved and goes to `deferred_threads` — **deferred
  threads get no reply**, because the disposition is not yours to state yet.

Reply first, resolve second. If the reply fails, leave the thread unresolved
and report it — a silent resolve is the outcome this ordering exists to
prevent.

To reply:

```bash
gh api graphql -f query='
  mutation($thread_id:ID!, $body:String!) {
    addPullRequestReviewThreadReply(
      input:{pullRequestReviewThreadId:$thread_id, body:$body}
    ) { comment { url } }
  }' -F thread_id=<id> -F body="$REPLY_BODY"
```

Replying does not unresolve a thread, so the order above is safe.

To resolve:

```bash
gh api graphql -f query='
  mutation($thread_id:ID!) {
    resolveReviewThread(input:{threadId:$thread_id}) {
      thread { id }
    }
  }' -F thread_id=<id>
```

#### Refetch the full body before acting

Only for the one thread you are about to fix:

```bash
gh api graphql -f query='
  query($id:ID!) {
    node(id:$id) {
      ... on PullRequestReviewThread {
        comments(first:1) { nodes { body } }
      }
    }
  }' -F id=<thread_id>
```

#### Skip stale reviews

Inline threads are already filtered by `isOutdated=false`. For top-level review
summaries, scan the body for a commit SHA ("reviewing commit `<sha>`", a
`/commit/<sha>` link). If a referenced SHA is present and != HEAD, skip it as
stale — the bot will re-evaluate shortly. With no SHA reference but a review
predating the latest commit by more than one push, prefer skipping: a stale fix
is worse than a small wait.

**Ambiguous threads never cause termination.** They go to `deferred_threads`
and are surfaced in the report.

### Step 5: Report

```
[triage] done — sha=<short_sha> qa-swarm=<ran|skip> resolved=<n> actioned=<n> promoted=<n> deferred=<n> noise=<n>
```

Break `deferred` down by source, e.g. `deferred=5 (3 ambiguous Copilot, 2 human)`.

The counts must **reconcile**: every unresolved non-outdated thread fetched
ends as resolved, actioned, promoted, deferred, or noise — never
seen-but-unhandled.

List under the summary:

- each **deferred** thread's author, `file:line`, and one-line reason — and
  where the reason is the no-touch list, say so explicitly
- each **resolved** thread's `file:line` with its reason or commit SHA

The in-thread replies are the durable audit trail; **the report is the summary
view**, and the place where deferrals — which carry no reply — are stated. Then
hand back — this skill does not sleep or self-loop; wrap it in `/loop` for
cadence.

### Step 6: Feed what you learned back into the profile

When triage confirms a real defect that the codebase's profile did not warn
about, that is worth three lines in `config/profiles/<repo>.md` under
`known_shapes:` — the shape, what it costs, and the procedure that would catch
it next time. The profile is how this collection gets sharper on a codebase
instead of re-deriving the same finding every quarter.

**Propose the entry; do not write it silently.** Print the suggested
`known_shapes` block at the end of the report and let the user add it. Never
edit a profile as part of an autonomous run — the profile is what governs this
skill's own permissions, and a skill that edits its own gate is not gated.

## The autonomy ladder

A thread is **actionable** only if all of these hold:

- the fix is described concretely enough that a reader knows exactly what to
  change
- the change is localised — one file, or a small set of tightly related edits
- applying it needs no new design decision, no new dependency, and no change to
  the PR's scope
- it is **not** on the no-touch list

Then place it on one of three tiers:

### Just do it — apply, push, reply with the SHA, resolve

Mechanical, single-file, with essentially one sensible way to do it:

- an unused import, variable, or private function with zero callers
- a typo in a log message, doc comment, or comment
- a missing immutability keyword on a parameter or field
- formatting, an unnecessary empty line, alignment
- a linter violation with one obvious correction

### Do it and say so — apply, push, reply with the alternative, resolve

More than one reasonable approach exists. Make the call, then **both the reply
and the report entry** must state the reasoning and the alternative considered
("did X because Y — alternative was Z, shout if you'd rather Z"). The reply is
what a reviewer scrolling the PR will see; surface it in the report too, rather
than folding it into a bare count, so you can redirect cheaply:

- a rename to match an established convention in the same module
- extracting a magic value to a constant or a configuration property
- adding a missing validation constraint alongside an existing one
- replacing an assertion that duplicates a stub with one that tests the
  behaviour
- tightening documentation that describes *how* rather than *what*

### Stop and ask — defer, unresolved

- anything multi-file, or touching more than one module
- anything requiring a design call — layering, an abstraction, Tell Don't Ask
- anything that changes a contract, a message shape, or a test's meaning
- anything where you cannot tell which outcome is better

**When in doubt about whether a fix is safe to apply at all, that doubt is the
stop-and-ask signal.** A nagging line in the report is cheaper than a wrong
push.

### Never auto-fix — overrides all three tiers, no exceptions

**The list in force is the profile's `no_touch` block.** Read it from
`config/profiles/<repo>.md` rather than from memory — it is per-codebase, and
the reasons for each entry are documented alongside it. Without a human-reviewed
profile this skill is read-only, so there is no case where this list is absent
but fixes are allowed.

A no-touch list generally covers the classes where that codebase's real defects
live — the persistence shapes, the contract boundaries, the delete paths, the
concurrency primitives. A "trivial" autonomous edit there is how a near-miss
becomes an incident.

Defer with the reason stated as `no-touch list: <which category>` so the report
makes the refusal visible rather than looking like an ordinary deferral.

## Bot trust profile

Automated reviewers are not uniformly reliable, and the failure is asymmetric:
they are good at the mechanical and confidently wrong about architecture.
Weight by category. A profile may override this with a `bot_trust:` block per
bot author; in its absence, use these defaults:

- **Mechanical and local** (unused import, dead code, a real typo, a missing
  immutability keyword) — reliable. Treat per the ladder.
- **Annotation and validation gaps** (a missing validation constraint, a
  missing nullability annotation) — usually right and worth applying, but it
  can change request behaviour, so it belongs in *do it and say so*, never
  *just do it*.
- **Concrete defect claims with a stated mechanism** (for example "this
  equality implementation navigates a lazily-loaded relationship, which throws
  outside the loading context") — often genuinely valuable, and historically
  the findings most worth endorsing. But they land on the no-touch list, so
  **defer them with the mechanism quoted in the report** rather than fixing
  them. Surfacing it prominently is the whole value.
- **Architecture, layering, naming, "consider extracting"** — this is where
  bots are confidently wrong most often. Never auto-apply. Classify as nit
  (resolve with "disagree — <reason>") or defer. Do not promote these through
  the ladder.

qa-swarm's own threads are already severity-tagged and evidence-bearing, so
classify them on their stated severity and evidence rather than through this
profile. Convergent findings carry higher confidence.

## Terminal conditions

Stop cleanly and print the report when any of:

- the PR is `MERGED` or `CLOSED`
- every unresolved thread has been classified and handled
- the author gate fails
- the user interrupts

Ambiguous findings are **not** a terminal condition — they go to
`deferred_threads` and are surfaced in the report.

## Graceful degradation

- **qa-swarm missing:** warn and continue — still triage the existing threads.
  The skill provides most of its value without a fresh review run.
- **Not the PR author:** stop, per the author gate. This is a refusal, not a
  degradation.
- **No human-reviewed profile:** run read-only, per the profile gate. Classify
  and report everything; fix, reply, resolve, and push nothing. State it in the
  first narration line and in the report.
- **No PR detected:** print a short note asking for a PR number or URL, and
  stop.
- **Push rejected (branch moved):** stop applying fixes, report what was
  committed locally and what was not pushed, and leave the affected threads
  unresolved and unreplied. **Never force-push.**
- **Reply rejected (thread locked, PR locked, permissions):** leave that thread
  unresolved and report it as unhandled. Never resolve a thread whose reply
  failed — the reply is the record, and resolving without one is the outcome
  the reply requirement exists to prevent.
- **User interrupts mid-run:** stop at the next natural checkpoint and print
  the report.

## Dependencies

- **`qa-swarm`** — loaded from disk (sibling directory in this collection, or
  `~/.claude/skills/qa-swarm/SKILL.md`). It owns loading its own reviewers.
- **`config/profiles/<repo>.md`** — supplies the `no_touch` list and the
  `reviewed_by_human` flag. Without both, this skill is read-only.
- `gh` CLI (`pr`, `api`, `api graphql`), authenticated — GitHub only.
- `git` for committing and pushing fixes.
