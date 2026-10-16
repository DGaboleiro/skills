# Stack pack: jvm-spring

JVM services on Spring Boot: JPA/Hibernate over a relational store with
migration tooling, optionally a document store, an event broker with
schema-first contracts, and BDD acceptance tests.

The dominant bug class on this stack is **the one with no compile error and no
failing test**: a lazy relationship navigated outside a transaction, an
annotation that silently does nothing, an enum constant that differs from the
contract by one underscore, a cascade that deletes rows nobody asked it to.
Unit tests built on fully-initialised objects pass through all of them.

## Signals

Detection selects this pack when it finds:

- a JVM build manifest (`pom.xml`, `build.gradle`, `build.gradle.kts`)
- Spring Boot starters, or `org.springframework` imports
- `jakarta.persistence` / `javax.persistence` imports, or `@Entity` classes
- a broker client dependency, or `@KafkaListener` / a broker template class

Individual personas still gate on their own signals: no ORM imports means no
`persistence` procedures here apply, whatever else matched.

## Persona: persistence

### Relational / JPA entities

For every entity in the diff:

1. **Compare the entity against the authoritative schema** at the profile's
   `schema_path` (or the migration set, if there is no single file). Column
   names, nullability, lengths, indexes, and `ON DELETE` behaviour. Report
   drift in either direction — an entity declaring an index the schema lacks, a
   schema column the entity has no field for, a nullable column mapped to a
   primitive. Cite both sides.

2. **`equals` / `hashCode`** — read the implementation, then:
   - Does it navigate a `@ManyToOne(fetch = LAZY)` or `@OneToOne(fetch = LAZY)`
     field? If so, grep every caller and every collection the entity is placed
     into, and determine whether any runs outside a `@Transactional` boundary.
     Cite the call site. This is `LazyInitializationException` or an NPE in
     production. The fix is to use the foreign-key column as its own field
     rather than navigating.
   - Does it include a **mutable** field? An entity in a `Set` whose hash
     changes mid-session produces duplicate inserts and
     `InvalidDataAccessApiUsageException`. Cite the setter or the collection
     mutation that changes it.

3. **Relationship ownership** — for every new repository on a child entity,
   check whether the aggregate root declares the collection. If it does not,
   trace the eviction/delete path and determine whether the child rows are ever
   reached. Cite the eviction method. Orphan rows are unbounded growth plus
   data that outlives its parent.

4. **`cascade` and `orphanRemoval`** — when present on a `@OneToMany`, look for
   any path that loads the parent, reconstructs it without the collection, and
   saves. Cite the copy or builder site: that path silently deletes every
   child. If the schema already declares `ON DELETE CASCADE`, the JPA cascade
   is redundant *and* dangerous.

5. **`@Transactional`** — for each repository method in the diff, establish
   which transaction it runs in by reading its callers. Flag reads spanning two
   tables with no transaction, writes without one, and `REQUIRES_NEW` that is
   not obviously deliberate. Check for a deliberate case before reporting.

6. **Queries** — for each `@Query` or derived method name, work out what it
   actually returns and whether the name describes it. Where the semantics are
   non-obvious (an `Or` in a derived name, a join, a projection), state the real
   result set and cite the test that pins it — or report that no test pins it.

7. **Migrations** — a schema change with no corresponding changeset/migration
   is a HIGH finding, as is a changeset that is not idempotent.

### Document stores

1. **Index mappings** — for each new or changed field: is it searched, sorted,
   or aggregated? If none of those, it should be excluded from indexing and
   doc-values. Cite the query layer to prove the field is never queried.

2. **Projections and source filters** — a source filter on a method whose
   return type is the full document silently does nothing. Check the return
   type against the filter, and check whether an integration test binds the two
   (an assertion that every field except the projected ones is null). Without
   that test the filter can be broken by an unrelated change with no signal.

3. **No ACID.** Do not report "should be transactional" on a document-store
   flow. If the change needs multi-document consistency, the finding is that it
   needs an outbox or an idempotent retry, not a rollback.

4. **Bulk operations** — single deletes or writes in a loop over a result set.
   Cite the loop.

5. **Mixing the Spring Data abstraction with the native client** in one
   repository — report with both call sites, citing the codebase's own
   convention if one is stated in its rule docs.

## Persona: messaging

### Contracts first

1. **Resolve every enum that crosses a topic against the contract artefact.**
   For each enum in a converter, mapper, serializer, or message model on the
   diff's path, read the corresponding definition at the profile's
   `contract_source` and compare constant names **verbatim**. A single
   underscore difference is a real production bug and there is no compile-time
   check for it. Cite the contract file, line, and constant.

   When the contract lives in another repository:

   ```bash
   gh api repos/<owner>/<contract-repo>/contents/<path> --jq '.content' | base64 -d
   ```

2. **`UNRECOGNIZED` / unknown-value handling** — if the producer adds a
   constant tomorrow, what does this code do? Check for the dual-meaning trap:
   one constant used both for "not set" and "unrecognised" means consumers
   cannot distinguish "nobody set it" from "something is broken". Cite both
   mapping sites.

3. **Message shape vs consumer expectation** — read the consumer. Does the
   publisher send one aggregate message keyed by entity, or N messages per
   item? Does it send the **full current state** or only what changed? If the
   consumer replaces on receipt and the producer sends a delta, consumers
   silently lose every value that did not change. Cite the consumer's handler.

4. **A dependency bump of the contract artefact is a contract change.** Diff
   the definitions between versions and report anything the JVM side does not
   handle.

5. **GraphQL schema changes** — nullability changes and argument changes are
   breaking. Cite the resolver and the agreed contract with the consumer.

### Stream semantics

1. **Offset strategy vs topic configuration.** A compacted topic, or a consumer
   that needs whole-topic context to build its state, needs `earliest`. Read the
   property and state what the topic requires and why. Cite the property file
   and the consumer's purpose.

2. **Idempotency under rebalance.** A partition can be reassigned while the
   previous consumer is still finishing an already-polled message, so two
   consumers write concurrently. Find-then-save collides with a constraint
   violation; an upsert does not. For every new write path on a consumer,
   determine which it is and cite the repository method.

3. **Exceptions in deserializers and consumers** — trace whether a thrown
   exception triggers the retry mechanism, and whether that retry is bounded.
   An unbounded retry on a poison message is a stalled partition. Cite the
   error-handler configuration.

4. **Tombstones** — for every delete or eviction path, check whether a
   tombstone is produced where the topic's consumers expect one.

5. **Ordering assumptions** — if the code assumes message order, check the
   partition key. Cross-partition ordering is not guaranteed; cite the key
   selection.

6. **Map key overwritten in a loop** — `map.put(constantKey, value)` inside a
   loop over a collection keeps only the last element, with no error. Any `put`
   with a non-varying key inside a loop is a finding; the value type should be a
   collection.

7. **Error segregation with no distinct handling** — two exception types that
   both end in the same log line and the same non-action. Cite both catch
   blocks. MEDIUM at most.

## Persona: authorization

1. **Enumerate the endpoints from the contract surface** — the OpenAPI
   documents, the controllers, or the GraphQL schema — not from the diff. You
   need the full set to find the gap.
2. **Map each endpoint to its enforcement**: the enforcer, the `@PreAuthorize`,
   the `@Secured`, or the evaluator call that guards it. Report any endpoint
   with no enforcement path at all, stating that you searched and did not find
   a guard.
3. **Factory and registry wiring.** Where enforcers are resolved through a
   factory or an enum, check both directions: an enforcer that exists but is
   never registered leaves its endpoint unguarded; a registration pointing at a
   missing enforcer fails at runtime. Cite the factory and the registration.
4. **New endpoint, copied guard.** When an endpoint is added by copying a
   neighbour, verify the guard matches the *new* resource rather than the one it
   was copied from. A version-mismatched enforcer is the shape.

## Persona: security

1. **Committed secrets** — a key, token, password, or connection string added
   to `application.properties`, `application.yml`, a profile-specific variant,
   or a test resource. Cite `file:line` and say what kind of value it is;
   **never reproduce the value**. A property resolved from the environment
   (`${DB_PASSWORD}`) is fine — a literal next to it is not.
2. **Untrusted input reaching an interpreter** — trace each new request,
   message, or header value to its sink. Report only where neither
   parameterisation nor escaping is present:
   - string-concatenated JPQL/SQL in an `@Query` or an `EntityManager` call,
     rather than a bound `:parameter`
   - a request value reaching `ProcessBuilder`/`Runtime.exec`
   - a request value reaching a `Path`/`File` without normalisation, or a
     redirect target
   - deserialization of attacker-controlled bytes, or a Spring Expression
     Language expression built from input
3. **New externally-reachable surface** — a new `@RestController` /
   `@RequestMapping` path on an internet-facing service, a widened
   `@CrossOrigin` or CORS configuration, a `permitAll()` added to a
   `SecurityFilterChain`, or a management/actuator endpoint newly exposed.
   State what became reachable and from where. Cite the security configuration
   class, not just the controller.
4. **Sensitive data in output** — a new log line, exception message, or
   `@ExceptionHandler` response carrying a token, credential, personal data, or
   a stack trace. Check what the object's `toString()` actually emits when an
   entity or request DTO is logged whole.
5. **Authentication and token handling** — JWT or token validation that skips
   signature, issuer, audience, or expiry; secret comparison with `equals`
   rather than a constant-time comparison; a disabled CSRF protection on a
   session-authenticated form endpoint. Cite the check that is missing.
6. **Dependency changes** — a new or bumped dependency in `pom.xml` /
   `build.gradle`, especially one overriding a version Spring Boot's dependency
   management pins. State the version and what you checked it against.

### Do not report

Missing security headers, CSRF on a stateless token-authenticated API, or
transport settings on a service that terminates TLS at an ingress it does not
own. Those are platform concerns on this stack, and reporting them trains the
reader to skip the lens.

## Persona: performance

1. **N+1** — any repository call inside a loop or a stream over a collection.
   Cite the loop and state the multiplier in terms of the real input size, taken
   from the ticket or the configuration, not "could be large".
2. **Count the reads in the flow.** Trace each request or message handler and
   count repository calls. Fetching the same aggregate more than once in one
   flow is a finding — state the call sites and the count.
3. **Unbounded writes** — `saveAll` over a collection whose size is driven by
   request or message content. Establish the ceiling: is the input capped
   anywhere? If not, that is the finding, and the fix is batching, not an
   API-level cap.
4. **Unbounded reads** — page sizes, `MAX_*` constants, document-store result
   sizes and aggregation bucket counts. A 10k result size means 10k objects in
   heap per request. State the response-size implication concretely and cite the
   constant.
5. **Blocking in async paths** — a `.get()`, a `join()`, or a synchronous cache
   load inside a virtual-thread or executor path serialises what was meant to be
   concurrent. Cite the blocking call.
6. **Executor lifecycle** — try-with-resources or an explicit `close()` on an
   executor held by an application-scoped bean shuts it down after first use.
   That pattern is for short-lived instances. Cite the bean's scope.
7. **`InterruptedException`** — caught separately, with the interrupt flag
   restored before re-throwing.
8. **Cross-instance assumptions** — a `synchronized` block, in-process lock, or
   local cache presented as coordination gives no guarantee across instances.
   Walk the interleaving explicitly (T1 reads → T2 writes → T1 acts on stale
   state) and state what the mechanism actually buys.

Where the codebase is instrumented (`@Timed`, a metrics registry), use it: if
the diff touches a path with an existing metric, say what that metric would be
expected to show.

## Persona: test-coverage

### Test mechanics

Report these only with the line cited; MEDIUM at most.

- `verify()` on a call that a `when()` in the same test already stubbed — the
  test asserts its own stub
- a repository stubbed with `when()` and then asserted not to have been called
- `ArgumentCaptor` where the class only delegates to an injected collaborator
  and an equality assertion on the converted value would do
- assertions that could be `containsExactly` on a constructed expected object
- tests asserting the JDK's or the framework's behaviour rather than the
  codebase's
- unit tests reproducing an integration test with more ceremony, where the
  integration test is cheap to set up
- controller tests that should be API tests with MockMvc, in the API module
- new classes — especially converters and mappers — with no test at all

### BDD / acceptance hygiene

- `Given` / `When` / `Then` / `And` clause correctness — a status assertion is a
  `Then`, not part of the `When`
- steps phrased so they can be reused rather than duplicated per feature
- steps in the right definitions class, and promoted to a shared superclass
  when used by more than one
- scenario names that describe what is actually asserted

### Suite wall-clock

Report any await, timeout, or sleep over ~5 seconds, with the total suite time
as context. Ten seconds spent establishing that something was *not* called is
pure cost on every build. Prefer an awaitility condition to a fixed sleep and
say which.

## Persona: spec-generality

- **Count implementations before reporting an interface**:
  `grep -r "implements <Name>"` plus mock usages in tests.
- **Ports are not speculative generality.** An interface declared in the domain
  module and implemented once in infrastructure is the architecture. Check the
  dependency-direction rule in the codebase's rule docs before reporting, and
  never report a port.
- **MapStruct `expression =` in a `@Mapping`** — once an expression is needed,
  implement the method by hand. Expressions are fragile and the generated tests
  do not catch a change to them.
- **Mixing MapStruct with hand-written converter interfaces** in one flow.
- **Static converters and validators** — inject them so they are testable.

## False positives

Constructs on this stack that look wrong and are deliberate. Do not report
these without evidence that this codebase means something different.

- **An interface with one implementation across a module boundary** — that is
  ports and adapters, not indirection for its own sake.
- **A converter or mapper layer between API and domain types** — deliberate on
  a hexagonal codebase; the coupling it prevents is the point.
- **`REQUIRES_NEW`** — sometimes genuinely required to commit an audit or
  outbox row independently of a rolling-back outer transaction. Read the caller
  before reporting.
- **No transaction on a document-store flow** — there is no transaction to
  have.
- **Field injection in test classes** — the framework's own convention.

## Conventions worth citing

- Bean Validation at the boundary (`@Valid` on the request body, `@NotNull` /
  `@NotEmpty` / `@NotBlank` on fields) rather than hand-rolled validators. A
  `@NotNull` without `@NotEmpty` on a collection is a gap: empty lists reach the
  datastore and do work for nothing.
- Configuration over constants for retry counts, timings, thresholds, caps and
  sizes.
- Dependency versions as properties, and not overriding what the Spring Boot
  dependency management already pins.
- Follow the existing metric and timer naming convention exactly; a finding can
  cite a neighbouring `@Timed` value as the evidence.
