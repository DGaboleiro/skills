# Stack packs

A stack pack is the concrete half of a persona. `references/personas.md`
defines *what a lens is looking for* in stack-neutral terms; a stack pack says
*which file to open and which construct to grep* on one technology.

A profile selects one with `stack: <name>`. With no pack — no profile, or
`stack: none` — the personas run their stack-neutral procedures, which are
weaker but never wrong for the wrong reason.

## Structure

A pack is a markdown file with one `##` section per persona it has anything to
say about. **Omit the personas you cannot make concrete.** A pack sharpens a
persona's stack-neutral procedure rather than replacing it, so an omitted
section simply leaves that lens running generically — which is the correct
behaviour. A vague section is worse than an absent one: it spends the persona's
attention without naming a file to open.

A pack is also not expected to enumerate a whole lens. Cover the checks this
stack makes concrete and leave the rest to the brief in
`references/personas.md`.

Within a section, write **procedures, not rules**. A procedure names a file to
open, a construct to search for, and what the finding looks like if the check
fails. "Be careful with transactions" is not a procedure. "For each repository
method in the diff, read its callers to establish which transaction it runs in;
flag reads spanning two tables with no transaction" is.

Each pack also carries a `## Signals` section listing what makes detection
pick this pack, and a `## False positives` section listing what reviewers
reliably get wrong on this stack.

## Writing a good pack

- **Every procedure ends in a citation.** The evidence rule is absolute: a
  finding names the file and line that proves it. Write procedures that produce
  one.
- **Name the sharp edges.** The value of a pack is the framework behaviour that
  has no compile error and no test failure. Lazy loading, silent no-op
  annotations, defaults that differ from what the name implies.
- **Say what not to report.** Every stack has a construct that looks wrong and
  is deliberate. Listing those is as valuable as listing the bugs.
- **No codebase names.** A pack is about a technology, not a service. Anything
  true of exactly one codebase belongs in that codebase's profile.

## Available packs

- `jvm-spring.md` — JVM, Spring Boot, JPA/Hibernate, a relational store,
  migration tooling, an event broker, schema-first IDL contracts, BDD
  acceptance tests.
- `_TEMPLATE.md` — copy this.
