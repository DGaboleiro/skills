# config/ — everything you customise

This directory is the whole customisation surface of the collection. The four
skills contain mechanism; this directory contains everything that is specific to
a language, a stack, or a codebase.

```
config/
  profiles/          per-codebase facts, the no-touch list, accumulated shapes
    README.md        profile format, tiers, detection table
    _TEMPLATE.md     copy this to <repo>.md
  stacks/            concrete detection procedures per technology stack
    README.md        how a stack pack is structured
    _TEMPLATE.md     copy this to <stack>.md
    jvm-spring.md    JVM / Spring Boot / JPA / Kafka
  failure-shapes.md  transferable failure shapes, stack-neutral
```

## Resolution ladder

Every skill resolves config the same way, stopping at the first hit:

1. `<collection root>/config/…` — when running from a checkout of this
   collection
2. `~/.claude/skills/qa-team/config/…` — the installed location
3. `~/.claude/skills/config/…` — alternative installed location

If nothing is found at any path, the skills still run: they fall back to
detection and stack-neutral procedures, and say so in the summary. **No skill
ever refuses for lack of config.** The one exception is `review-triage`, which
declines to *write* without a human-reviewed profile — see the write gate in
`profiles/README.md`.

## The three things you can change

**A profile** (`profiles/<repo>.md`) says what is true about one codebase: its
modules, its schema path, which personas make sense, what must never be
auto-edited. Written once per codebase, by hand or from an `--init-profile`
draft.

**A stack pack** (`stacks/<name>.md`) says how to check a technology
concretely: which file to open, which annotation to grep, what the framework's
sharp edge is. Written once per technology, reused across every codebase on it.
A profile names its pack with `stack: <name>`.

**Failure shapes** (`failure-shapes.md`) are the stack-neutral patterns worth
pattern-matching against on any codebase. Per-codebase shapes belong in that
codebase's profile under `known_shapes:`, not here.

## Adding a new stack

1. `cp stacks/_TEMPLATE.md stacks/my-stack.md`
2. Fill in the sections you can answer concretely. Leave the rest out — an empty
   section is better than a vague one, because the personas fall back to their
   stack-neutral procedure rather than following a procedure that does not fit.
3. Reference it from a profile: `stack: my-stack`.

You do not need to edit any `SKILL.md` to add a stack or a codebase. If you
find yourself editing one, that is a sign the mechanism is missing something —
prefer widening the config format.
