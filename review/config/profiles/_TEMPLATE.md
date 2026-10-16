# Profile: <repo-name>

Copy this file to `<repo-name>.md` and fill in what you know. **Delete any key
you cannot answer** — a missing key falls back to detection, a wrong key
produces confident nonsense.

```yaml
repo: <repo-name>
base: main
forge: github

stack: <name from config/stacks/, or omit for stack-neutral only>

modules:
  api:
  domain:
  infrastructure:
  application:
  tests:

personas:
  persistence: auto
  messaging: auto
  authorization: auto
  security: auto
  performance: on
  test-coverage: on
  spec-generality: on

persistence_tech: []
messaging_tech: []
contract_mode: none
contract_source:
schema_path:
feature_paths: []

issue_tracker: none
ticket_pattern:

rule_docs: []

reviewed_by_human: false
no_touch: []   # TODO — review-triage stays read-only until this is filled in
               # and reviewed_by_human is set to true

bot_trust: {}

known_shapes: []
```

## Architecture notes

<What shape is this codebase? Which way do dependencies point? Which layering
rules actually apply, and which would be false positives here? If there is no
domain module, say so explicitly — that single line prevents a whole class of
wrong finding.>

## Known false positives

<Things a reviewer reliably gets wrong on this codebase, and why they are
fine. This is the highest-value prose in the file. One bullet each.>

## Why each `no_touch` entry is there

<One line per entry. The list is only trustworthy if the reasons are written
down — otherwise the next person widens it or narrows it blind.>

## Contract surface

<What does this codebase promise to other systems, and where is that promise
written? Which consumers break if it changes?>
