# Review skills

A reusable, codebase-agnostic PR review collection for Claude Code. Four
skills plus one configuration directory. Nothing in the skills is specific to
a language, a framework, or a codebase — all of that lives in `config/`.

```
review/
  config/            everything you customise — see config/README.md
    profiles/        per-codebase facts, no-touch list, accumulated shapes
    stacks/          concrete detection procedures per technology
    failure-shapes.md
  qa-swarm/          the orchestrator — start here
  qa-team/           the evidence pass and its seven personas
  opinion-review/    the opinion pass and its swappable voice
  review-triage/     triages the review conversation on your own PRs
```

## The skills

**`qa-swarm`** — the entry point. Assigns every changed file to a reviewer up
front, runs the evidence pass and the opinion pass in parallel over the full
diff, adds a router-chosen depth pass on risky hunks, merges the results, and
reports. Reports to the terminal by default; posts to GitHub only with
`--post`. One run is the whole review — it is not meant to be run twice for
more findings.

**`qa-team`** — the evidence pass. Seven specialist personas (`persistence`,
`messaging`, `authorization`, `security`, `performance`, `test-coverage`,
`spec-generality`), of which only the enabled ones run. Every finding must cite
something read outside the diff and name what would falsify it. No citation,
no finding.

**`opinion-review`** — the opinion pass. Fast and broad over the whole diff:
design, layering, Tell Don't Ask, naming, test mechanics, nits. Its register
loads from `voice.md`, which you can swap or delete.

**`review-triage`** — triages the review conversation on a PR **you authored**.
Classifies every unresolved thread, applies the clearly-safe fixes through an
autonomy ladder, replies with the disposition before resolving, and defers
anything a human has touched. Read-only unless the codebase has a
human-reviewed profile.

The two review passes are deliberately independent: neither knows the other
ran. When they converge on the same line, that convergence is the
highest-confidence output the collection produces.

## Getting started

Nothing is required. Point `qa-swarm` at a PR and it detects what it can:

```
/qa-swarm
/qa-swarm 219
/qa-swarm 219 --post
```

To make it sharper on a codebase you work in often:

```
/qa-swarm --init-profile
```

That writes a draft `config/profiles/<repo>.md` from detection. Open it, fill
in what detection could not establish, and add the prose sections — the
**known false positives** section is the highest-value thing in the file.

To let `review-triage` apply fixes on that codebase, a **person** must fill in
the profile's `no_touch` list and set `reviewed_by_human: true`. `--init-profile`
deliberately leaves both alone; see `config/profiles/README.md` for why.

## Customising

Three levers, none of which require editing a `SKILL.md`:

| You want to… | Edit |
| --- | --- |
| Teach it about one codebase | `config/profiles/<repo>.md` |
| Teach it about a technology | `config/stacks/<name>.md` |
| Change how the reviewer sounds | `opinion-review/voice.md` |

If you find yourself editing a `SKILL.md` to accommodate a codebase or a
stack, that is a signal the config format is missing something — prefer
widening the format.

## Installing

Copy the four skill directories into `~/.claude/skills/`, and `config/` into
`~/.claude/skills/qa-team/config/`:

```bash
cp -R qa-swarm qa-team opinion-review review-triage ~/.claude/skills/
mkdir -p ~/.claude/skills/qa-team/config
cp -R config/. ~/.claude/skills/qa-team/config/
```

The trailing `/.` matters: `cp -R config <dest>/config` would nest a second
`config/` inside the first when the destination already exists, which is what
happens on every re-install.

Skills resolve config collection-root first, so running from a checkout of
this directory picks up local edits without installing. That is the intended
development loop: edit here, run here, install when settled.

These skill names match the ones that may already be installed. Installing
replaces them.

## What it does not do

- **Other forges.** GitHub only. Every thread, review and resolve operation
  goes through `gh`.
- **A security audit.** The `security` persona is detection-gated and
  deliberately narrow — secrets in the diff, untrusted input reaching an
  interpreter, new external surface. When it does not run, the summary says so.
  Run a dedicated security review for the real thing.
- **Post without being asked.** `--post` must be explicit, and posting to
  someone else's PR always asks first.
- **Write without a gate.** `review-triage` refuses to run on a PR you did not
  author, and refuses to modify anything on a codebase without a human-reviewed
  no-touch list.
- **Silently narrow.** Every run states what it did not examine. A summary that
  lists findings without saying what was skipped invites the reader to assume
  full coverage, and that is the failure mode the whole design is built to
  avoid.

## Dependencies

- `gh` CLI, authenticated
- `git`
- Atlassian MCP — optional, only when a profile sets `issue_tracker: jira`
