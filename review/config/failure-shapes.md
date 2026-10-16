# Transferable failure shapes

Failure modes that recur across codebases regardless of language or framework.
Each entry gives the **shape** (so you can recognise it in a new diff), what it
**costs** if it ships, and the **detection procedure** to run.

Use these for pattern-matching, not as a checklist to recite. **A shape is not
a finding.** "This resembles the orphan-rows pattern" is worth nothing until you
have cited *this* diff's delete path. The shape tells you where to look; the
citation is the finding.

What these have in common: none of them fail loudly. There is no exception at
startup, no compile error, and usually no failing test — which is exactly why
a procedure catches them and ordinary reading does not.

Codebase-specific shapes belong in that codebase's profile under
`known_shapes:`, not here. This file stays transferable.

---

## Data & persistence

### Orphan records the delete path never reaches

- **Shape** — a child record gets its own write path while the aggregate root
  does not declare the relationship to it.
- **Cost** — children survive the parent. Deletion is driven from the parent,
  so the child rows are never removed: unbounded growth, plus data that outlives
  the thing that gave it meaning.
- **Detect** — for every new child write path, check whether the root declares
  the collection. Then read the delete/eviction path and confirm whether it
  reaches the child. Cite the delete method.

### Identity computed from a lazily-loaded or mutable field

- **Shape** — an equality or hashing implementation that reads a relationship
  loaded on demand, or a field that changes during the object's lifetime.
- **Cost** — the lazy case throws whenever the object is compared outside the
  loading context. The mutable case silently breaks set membership: after a
  mutation the same record is treated as new, producing duplicates.
- **Detect** — read the implementation, then find every caller and every
  collection the object enters. For lazy fields, determine whether any caller
  runs outside the loading boundary. For mutable fields, find the setter.

### Cascading delete triggered by a partial reconstruction

- **Shape** — a parent that cascades deletes to children, plus any path that
  loads the parent, rebuilds it without the collection, and saves.
- **Cost** — that save silently deletes every child row. Nothing throws.
- **Detect** — find every copy, builder, or partial reconstruction of the
  parent. If the storage layer already cascades on its own, the application-level
  cascade is redundant *and* dangerous.

### A query whose name misdescribes its result set

- **Shape** — a derived or named query whose identifier reads as a narrower
  filter than the query actually applies.
- **Cost** — callers assume a smaller result set than they get. Often the
  behaviour is intended, but nothing says so and no test pins it, so the next
  change breaks it silently.
- **Detect** — for any non-obvious query name, state the real result set and
  cite the test that pins it. If no test pins it, that is the finding.

### A projection or filter that silently does nothing

- **Shape** — a projection, field filter, or partial-fetch directive declared
  on a method whose return type is the full object.
- **Cost** — the optimisation is a no-op and every call fetches everything.
  Nothing fails, so it survives indefinitely and the performance work it
  represented was never delivered.
- **Detect** — compare the directive against the return type. Then check
  whether a test binds the two. Without that test an unrelated change can break
  it with no signal.

### Delete or cleanup keyed on the wrong timestamp

- **Shape** — a scheduled cleanup selecting on creation time where the
  requirement is about when the entity *ended*, *expired*, or was *requested*
  for deletion.
- **Cost** — it deletes live data. Something created long ago but still active
  matches the filter.
- **Detect** — read the requirement's definition of the cleanup window and
  compare it against the column the query filters on. Quote both.

### Aggregate lost when its last child is removed

- **Shape** — a parent that exists only as a denormalised field on its
  children, so removing every child erases the parent.
- **Cost** — rare but reachable. The parent can never be listed or queried
  again and there is no record it existed.
- **Detect** — for any denormalised hierarchy, ask what remains when the last
  child is deleted. Where there is no clean fix, the finding is that it needs a
  product decision, not silence.

---

## Contracts & messaging

### Contract constant drift

- **Shape** — an application-side constant that does not match the
  contract-side constant it maps to. A differing separator, case, or
  abbreviation.
- **Cost** — a runtime mapping failure on a path with no compile-time check,
  surfacing only when that specific value is produced.
- **Detect** — resolve every constant that crosses a service boundary against
  the contract artefact, comparing names **verbatim**. Cite the contract file,
  line, and constant. Never compare from memory.

### Snapshot that ships only the delta

- **Shape** — a producer sends the items that changed, where the consumer
  contract is full current state.
- **Cost** — consumers replace their state with the partial payload and
  silently lose everything that did not change in this message.
- **Detect** — read the consumer. Does it replace or merge on receipt? Then
  confirm the producer sends what that implies. Cite the consumer's handler.

### One message per item where an aggregate is expected

- **Shape** — a loop publishing one message per child, where the contract is
  one message per parent carrying a collection of children.
- **Cost** — consumers cannot distinguish a complete set from a partial one,
  and ordering between the per-item messages is not guaranteed.
- **Detect** — compare the publish loop against the contract's message shape. A
  map or list field in the contract is the tell.

### Map key overwritten inside a loop

- **Shape** — a put with a constant or non-varying key inside a loop over a
  collection.
- **Cost** — only the last element survives, with no error anywhere.
- **Detect** — any put with a non-varying key inside a loop. The value type
  should be a collection.

### Consumer start position not matching the topic's semantics

- **Shape** — reading from the latest position on a stream whose consumer needs
  whole-history context to build its state.
- **Cost** — the service starts with an incomplete view and behaves correctly
  only for entities that happen to be republished after startup. Correct in
  every test, wrong on every deploy.
- **Detect** — read the stream's configuration and the consumer's purpose.
  State what the stream requires and why.

### Duplicate concurrent write during reassignment

- **Shape** — read-then-write on a consumer path.
- **Cost** — during a rebalance or failover, work can be reassigned while the
  previous owner is still finishing an in-flight message, so two writers collide.
  Read-then-write throws; an atomic upsert is idempotent.
- **Detect** — for each new write on a consumer path, determine which it is and
  cite the method.

### Unknown-value handling with a dual meaning

- **Shape** — one constant used both for "not set" and "unrecognised".
- **Cost** — consumers cannot distinguish "nobody set it" from "the producer
  sent something we do not know about", so a genuine contract break looks
  exactly like normal traffic.
- **Detect** — cite both mapping sites and ask what happens when the producer
  adds a value tomorrow.

---

## Performance & scale

### Same entity fetched repeatedly in one flow

- **Shape** — a handler that loads the same aggregate once to validate, once to
  look something up, and once to act.
- **Cost** — a multiple of the read load on a path that is usually already hot.
- **Detect** — trace the handler and count the calls. State the call sites and
  the count; a count is a finding, "seems inefficient" is not.

### Unbounded write driven by request or message content

- **Shape** — a bulk write over a collection whose size comes from the caller,
  with no cap anywhere upstream.
- **Cost** — one statement per element in a single transaction; latency and
  lock duration grow with input.
- **Detect** — establish the ceiling on the input. If there is none, the
  finding is batching. Note that a cap added at the API layer is usually the
  wrong layer — if writes are the problem, fix the writes.

### Unbounded read size or aggregation bucket count

- **Shape** — a large result-size constant, or an aggregation bucket count
  raised far above the engine's default.
- **Cost** — the whole result set in heap per request, and a response size
  nobody has measured. Defaults are usually low for a reason.
- **Detect** — for each size constant, state the concrete response-size
  implication and whether pagination exists. A limit that is correct for one
  entity type is not automatically correct everywhere.

### In-process lock presented as coordination

- **Shape** — a lock, cache, or counter local to one instance, guarding a
  read-modify-write that spans instances.
- **Cost** — none of the intended guarantee, plus it makes debugging harder by
  implying a safety that is not there.
- **Detect** — walk the interleaving explicitly and state what the mechanism
  actually buys. If the answer is "two reads that happen to land on the same
  instance", that is the finding.

### Resource closed by scope-bound cleanup in a long-lived holder

- **Shape** — a pool, executor, or client shut down by per-use cleanup, while
  held by something that lives as long as the process.
- **Cost** — it works once, then every subsequent use fails or silently
  degrades.
- **Detect** — check the holder's lifetime against the resource's cleanup.

### Redundant write on every message

- **Shape** — an update path that runs unconditionally on ingestion, whether or
  not the incoming message changes anything.
- **Cost** — not incorrect, but it multiplies writes on what is usually the
  highest-volume path in the service.
- **Detect** — ask what happens when the message carries no change for this
  concern. The component that owns the correct state should decide whether
  there is anything to write.

---

## Cross-cutting

### Invariant asserted in documentation but not enforced

- **Shape** — a field combination the domain treats as impossible, with no
  validation raising on it.
- **Cost** — the impossible state reaches the persistence or publish layer and
  behaves arbitrarily.
- **Detect** — for each documented or implied invariant, find the code that
  enforces it. If nothing does, say which input produces the impossible state.

### Failure with no identifier in the log and no metric

- **Shape** — a catch block that logs that something failed without naming
  *which* entity, on a path with no failure counter.
- **Cost** — the incident is visible in aggregate and unactionable in detail.
  You know the operation is failing; you cannot say for what.
- **Detect** — for every failure path in the diff, check the log line for the
  entity identifier and check whether a metric exists for the failure, not just
  for the success.

### Validation duplicated at a boundary that already validated

- **Shape** — defensive checks on a field that was already validated when it
  entered the system.
- **Cost** — not a defect, but it obscures where the real contract is enforced,
  and the two checks drift.
- **Detect** — find the ingestion-time validation and cite it. If it exists and
  is equivalent, the inner check buys nothing.

### Production change with no test change in the same diff

- **Shape** — exactly what it says.
- **Cost** — the behaviour is unpinned. The next refactor changes it silently.
- **Detect** — mechanical, and the highest-yield single check in a review. Name
  the changed behaviour and the test file that should have moved with it. Check
  the integration and acceptance suites before reporting — coverage may live
  somewhere other than where you looked.
