# `java(fn)` Organization — Introductory & Tutorial Guide

Functional programming brings clarity and predictability to code, but in idiomatic Java, developers often hit friction: exceptions used for ordinary control flow, stream pipelines broken by checked exceptions, mutable wrappers introduced just to pass state down a chain, and signatures that hide whether an operation can fail.

`java(fn)` is a suite of lightweight, dependency-free Java libraries designed to make functional programming practical, readable, and safe in modern Java. Rather than imposing an alien paradigm or heavy runtime overhead, it gives you composable, type-safe primitives that fit naturally into standard Java idioms.

This guide serves a dual purpose:

* **As an introduction:** Read from the beginning to understand how `java(fn)` reshapes everyday error handling, data flow, and stream processing.
* **As a reference:** Jump directly to any module or type below for idiomatic usage, patterns, and API details.

All modules require Java 17+, have zero third-party runtime dependencies, and are published independently so you can adopt only what your project needs:

| Project | Artifact | Current version | Overview |
|---------|----------|-----------------|----------|
| `javafn` (core) | `org.javafn:javafn` | 2.4.0 | Explicit error handling via `Result`, `Try`, `Either`, `ResultBatch`, `ResultFold`, and primitive-specialized variants |
| `javafn-tuples` | `org.javafn:javafn-tuples` | 1.1.5 | Immutable, strongly-typed `Pair`, `Trio`, `Quad`, `Index`, primitive specializations, and stream companions |
| `javafn-utils` | `org.javafn:javafn-utils` | 0.2.0 | Lightweight developer ergonomics (`ToDo`, `Expect`, `RestartingThread`, `Data`, `Haltable`, `Iter`) |

---

## Dependency Setup

Add the modules you need to your build configuration:

**Maven**

```xml
<dependency>
    <groupId>org.javafn</groupId>
    <artifactId>javafn</artifactId>
    <version>2.4.0</version>
</dependency>
<dependency>
    <groupId>org.javafn</groupId>
    <artifactId>javafn-tuples</artifactId>
    <version>1.1.5</version>
</dependency>
<dependency>
    <groupId>org.javafn</groupId>
    <artifactId>javafn-utils</artifactId>
    <version>0.2.0</version>
</dependency>
```

**Gradle**

```gradle
implementation 'org.javafn:javafn:2.4.0'
implementation 'org.javafn:javafn-tuples:1.1.5'
implementation 'org.javafn:javafn-utils:0.2.0'
```

*Compatibility & Stability:* All modules target Java 17 bytecode. Core APIs follow semantic versioning within major releases; minor naming refinements continue to lean toward idiomatic Java style rather than Scala conventions.

For questions or discussions, contact `org.javafn`at`javafn.org` or open an issue on GitHub.

---

## `javafn` (Core)

The core module rethinks how failure and alternative values are modeled in Java. In conventional code, methods throw exceptions when things go wrong, forcing callers to guess what might fail, cluttering call sites with `try/catch` blocks, and making stream pipelines awkward to write.

`javafn` moves failures into the type system: methods explicitly declare what they return on success and failure via `Result<OK>`. Complementing `Result`, the library provides `Try` to bridge throwing legacy APIs, `Either` for neutral sum types where neither side represents an error, `ResultBatch` and `ResultFold` for aggregating validation failures across homogeneous streams or heterogeneous multi-field operations, and primitive specializations to avoid auto-boxing overhead.

---

### `Result<OK>`

A `Result<OK>` represents an operation that has completed: it is either a success (`Result.Ok<OK>`) holding a value, or a failure (`Result.Err<OK>`) holding an `AnyError`. Because `Result` is a sealed interface, callers are guided by the compiler to handle both outcomes explicitly. Unchecked exceptions no longer hide behind innocent method signatures, and errors can be transformed, chained, or recovered from fluently.

#### Construction

Create results using `Result.ok(...)` and `Result.err(...)`. Errors can be constructed from plain messages, formatted strings, exceptions, or domain enums:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_creation -->
```java
final Result<Foo> ok = Result.ok(new Foo());
final Result<Foo> err = Result.err("something went wrong");
final Result<Foo> errEx = Result.err(new IllegalStateException("boom"));
final Result<Foo> errEnum = Result.err(DomainError.INVALID_INPUT);

// AnyError factories
final AnyError a = AnyError.from("simple message");
final AnyError b = AnyError.from("code %d not found", 404);
final AnyError c = AnyError.from(new NumberFormatException("not a number"));
final AnyError joined = a.join(b);        // ErrorList, messages joined with "\n"
final AnyError alsoJoined = AnyError.joined(a, b, c);

// AnyError.fail is shorthand for Result.err(AnyError.from(...))
final Result<Foo> failed = AnyError.fail("validation failed");
final Result<Foo> other = AnyError.from("another error").fail();
```

`AnyError` is an open interface, making it straightforward to implement domain-specific error representations when needed. Because errors are most often formatted into log statements or HTTP response bodies, every `AnyError` provides a `.message()` method as its foundational contract.

#### Inspecting a Result

In modern Java, pattern matching with `instanceof` is the cleanest and safest way to branch on a result—the compiler guarantees you only access `asOk.value()` or `asErr.value()` inside the matching branch:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#variant_inspect -->
```java
final Result<Foo> res = doWork();
if (res instanceof Result.Ok<Foo> asOk) {
    final Foo foo = asOk.value();
    foo.doFooThings();
} else if (res instanceof Result.Err<Foo> asErr) {
    final AnyError err = asErr.value();
    System.err.println("Oh no! " + err.message());
}
```

When integrating with standard Java APIs that expect `java.util.Optional`, `opt()` and `optErr()` provide zero-ceremony views of each variant:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#optional_view -->
```java
final Result<Foo> resFoo = doWork();
final Foo foo = resFoo.opt().orElseGet(() -> new Foo(
        "Create default value if doWork produced an error"));
final Result<Bar> resBar = doWork(foo);
resBar.optErr().ifPresent(err ->
        System.err.println("An error was returned: " + err.message()));
```

#### Transforming Results

Results chain seamlessly through functional transformations. Use `map` to transform successful values, `flatMap` to chain dependent operations that each return a `Result`, and `flatRecover` to gracefully handle and recover from specific error cases:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#mapping_results -->
```java
final Result<Foo> resFoo1 = doWork();
final Result<Foo> resFoo2 = resFoo1.map(Foo::updateState);
final Result<Bar> resBar = resFoo2.flatMap(foo -> doWork(foo));
resBar.ifErr(theErr -> System.err.println(theErr.message()));
final Result<Bar> maybeRecovered = resBar.flatRecover(err -> {
    if (err instanceof AnyError.EnumError<?> domainErr &&
            domainErr.error().equals(DomainError.FOO_NOT_FOUND)) {
        // try to recover
        return doWork(new Foo("Try again with good Foo"));
    } else {
        // Leave it as an err
        return Result.err(err);
    }
});
```

#### Early Returns & Escape Hatches

Unlike languages like Rust that feature a native `?` try operator, Java requires an explicit mechanism to propagate errors early out of multi-step computations. A concise, idiomatic approach is to isolate the intermediate computation in a local scope block, pattern-matching both sealed variants to return errors early with `.into()` while binding the success value cleanly for subsequent steps. Because Java 17 does not yet recognize sealed-interface `if`/`else if` chains as exhaustive for definite assignment, add a defensive `else` calling `Expect.exhaustiveMatchOnSealedType(...)`:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#escape_hatch -->
```java
public static Result<Bar> demoEscapeHatch() {
    final Foo foo; {
        final Result<Foo> maybeFoo = doWork();
        if (maybeFoo instanceof Result.Err<Foo> asErr) {
            return asErr.into();
        } else if (maybeFoo instanceof Result.Ok<Foo> asOk) {
            foo = asOk.value();
        } else {
            throw Expect.exhaustiveMatchOnSealedType(Result.class);
        }
    }
    // Use foo here.  maybeFoo is not in scope.
    foo.doFooThings();
    foo.updateState();
    return doWork(foo);
}
```

In Java 21+, pattern-matching switch statements make this escape hatch even more concise (and the `default` branch is no longer needed):

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#switch_expression -->
```java
public LongResult switchExpression() {
    final int intermediate;
    switch (getCount()) {
        case IntResult.Err asErr -> { return asErr.intoLong(); }
        case IntResult.Ok asOk -> intermediate = asOk.value();
        default -> throw Expect
                .exhaustiveMatchOnSealedType(IntResult.class);
    }
    // For Java 21+, this is the preferred escape hatch syntax
    // (and the default branch is no longer needed).

    return LongResult.ok(intermediate + 1);
}
```

`Err.into()` (and primitive equivalents `intoInt()`, `intoLong()`, `intoDouble()`, and `intoVoid()`) allows you to adapt the expected `OK` type of an error without modifying the error itself. This makes it effortless to bubble up an intermediate failure when the enclosing method has a different success type. (Note that `.into()` is available directly on the `Result.Err` variant, such as within a pattern match; transforming an unknown `Result` variant's type still uses `map`).

#### Side Effects & Consumption

When you need to trigger side effects without interrupting a fluent pipeline, `ifOk` and `ifErr` execute consumers and return the original `Result` unmodified:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#side_effects_ifok_iferr -->
```java
final Result<Foo> res = Result.ok(new Foo());

res.ifOk(v -> System.out.println("Ok: " + v))
   .ifErr(e -> System.err.println("Err: " + e.message()))
   .map(Foo::updateState);
```

To terminate a chain and handle both outcomes in a single call, `consume(errFn, okFn)` runs the appropriate side-effect, while `reduce(errFn, okFn)` collapses both branches down to a single unified return value:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#consume_and_reduce -->
```java
doWork().consume(
        err -> System.err.println(err.message()),
        Foo::doFooThings);

final Bar bar = doWork().reduce(
        err -> {
            System.err.println(err.message());
            return new Bar();
        },
        foo -> foo.safeBarGenerate("Both lambdas produce a Bar")
);
```

#### Conditional Checks & Predicates

`Result` supports expressive filtering and predicate tests. Use `filter` (which yields true if not an `Ok`, or if the predicate passes) or `isOkAnd` (which requires both success and a passing predicate). Complementary methods exist for errors:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#predicates -->
```java
final IntResult r = IntResult.ok(10);

// || semantics: true if not an ok, else predicate result
final boolean okIfPositive = r.filter(i -> i > 0);

// && semantics: false if not an ok, else predicate result
final boolean okAndPositive = r.isOkAnd(i -> i > 0);

// error-side equivalents
final IntResult err = IntResult.err("bad");
final boolean errMatches = err.filterErr(
        e -> e.message().contains("bad"));
final boolean errAndMatches = err.isErrAnd(
        e -> e.message().contains("bad"));
```

#### Recovery & Conditional Invalidation

To convert errors back into usable success values when certain conditions match, use `recoverIf`. Conversely, use `failIf`, `failIfMsg`, or `failIfEx` to invalidate an otherwise successful result that fails business assertions:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#recover_if -->
```java
final IntResult recovered = IntResult.err("parse failed")
        .recoverIf(
            e -> e.message().contains("parse"),
            e -> 0);
```

`failIf` / `failIfMsg` / `failIfEx` do the reverse: turn an `Ok` into an `Err` when a predicate matches:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#fail_if -->
```java
final Result<Foo> checked = Result.ok(new Foo("hello"))
        .failIf(
            not(Foo::isStateValid),
            foo -> AnyError.from("validation failed"));
```

#### Aggregating Results with `Result.batch()`

When processing multiple items in a stream or collection, fail-fast behavior is often undesirable—you usually want to collect all successes and report every failure. Collecting into a `ResultBatch` preserves all successes alongside all encountered errors:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_batch -->
```java
final List<Result<Foo>> results = List.of(
        Result.ok(new Foo("A")),
        Result.err("boom"),
        Result.ok(new Foo("B")),
        Result.err("bang")
);

final ResultBatch<Foo> batch = results.stream().collect(Result.batch());
// batch.errors() ==> ["boom", "bang"]
// batch.oks() ==> [fooA, fooB]

final Result<List<Foo>> folded = batch.fold();
// folded -> Err(joined errors) because there were errors
```

#### Stream Companions: `Result.Errs` and `Result.Oks`

When working inside Java streams, repeatedly writing lambdas of the form `res -> res.map(...)` adds syntactic noise. The companion classes `Result.Errs` and `Result.Oks` provide higher-order functions designed specifically for readable stream operations.

To unwrap a stream of `Result<T>` into a stream of `T` (or `AnyError`) safely in a single step—without separate filter/unwrap stages—pair Java's `Stream::mapMulti` with `Oks.extract()` / `Oks.extractOr(...)` (or `Errs.extract()` / `Errs.extractOr(...)`):

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#filter_map_with_side_effects -->
```java
// Discard errors and keep only ok values
final List<UUID> okOnly = randomResults().stream()
        .mapMulti(Oks.extract())
        .toList();

// Keep ok values while handling each error as a side effect
final List<UUID> validIds = randomResults().stream()
        .mapMulti(Oks.extractOr(err -> System.err.println("Error: " + err.message())))
        .toList();

// Collect only the errors (discarding ok values)
final List<AnyError> errors = randomResults().stream()
        .mapMulti(Result.Errs.extract())
        .toList();
```

Combining `Oks` and `Errs` helpers lets you transform, validate, handle errors, and unwrap in one fluent pipeline:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_errs_oks -->
```java
final Result<Foo> result1 = Result.ok(new Foo());
final Result<Foo> result2 = Result.err("failed");

final List<Foo> validFoos = Stream.of(result1, result2)
        .map(Result.Errs.map(e ->
                e.withContext("During example")))
        .map(Oks.map(Foo::updateState))
        .map(Oks.failIf(
                not(Foo::isStateValid),
                foo -> AnyError.from("invalid state")))
        .mapMulti(Oks.extractOr(e -> {
            if (e.message().contains("fatal")) {
                System.err.println(e);
            } else {
                System.out.println(e);
            }
        }))
        .toList();
```

The primitive result companions (`IntResult.Oks`, `LongResult.Oks`, `DoubleResult.Oks`) provide matching `extract()` and `extractOr(...)` helpers for `mapMultiToInt`, `mapMultiToLong`, and `mapMultiToDouble` so streams stay unboxed end to end.

**TODO** — `flatRecover` vs `recoverIf`: the idiomatic distinction between the two isn't fully settled yet. Write a comparison example (recover a known error vs. transform an error into a new ok value).

---

### Tool: `Try`

**How it improves your code.** `Try` converts exception-throwing code into `Result`s. It is the on-ramp for legacy or JDK APIs that throw, and it is essential inside streams, where Java does not permit checked exceptions in lambdas. `Try` catches `Exception` (not `Throwable`, which usually signals something fatal) and wraps it in an `AnyError.ExceptionError`.

**Usage**

Note the following examples use number parsing.  This is only for demo purposes.  You should prefer the Results class, which redefines these methods, replacing throws statements with return statements.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#try_usage -->
```java
final Result<Integer> parsed = Try.toGet(
        () -> Integer.parseInt("42"));   // Ok(42)
final Result<Integer> bad = Try.toGet(
        () -> Integer.parseInt("zzz"));  // Err
final Result<Bar> maybeBar = Try.toGet(resource::readFoo)
        .map(Foo::safeBarGenerate);

// Primitive supplier
final IntResult parsedInt = Try.toGetInt(
        () -> Integer.parseInt("42"));

// Runnable that might throw -> VoidResult
final VoidResult maybeFlushed = Try.to(resource::flush);

// In streams
final List<String> numbers = List.of("1", "2", "zzz", "4");

final IntResultBatch results = numbers.stream()
    .map(Try.toMapToInt(Integer::parseInt))
    .collect(IntResult.batch());
```

`toUse(ThrowingConsumer)` is the stream-friendly form of `to(ThrowingRunnable)`; it returns a function rather than executing immediately:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#try_to_use -->
```java
final long failedCloses =
        getClientFoos().stream()
        .map(Foo::open)
        .map(Try.toUse(Closeable::close))
        .filter(VoidResult::isErr)
        .count();
```

**TODO** — `Try` cannot let you select which exception types to catch. Document the recommended workaround (catch `Exception`, then inspect `except()` / pattern-match on the wrapped exception). Show a worked example of filtering `Try` results by exception type.

**TODO** — verify exact naming: `toGet`, `toMap`, `toUse`, `to`, and the primitive variants. Cross-check against the production codebase.

---

### Tool: `Results`

Methods in this class are alternatives to exception throwing variants.  Unlike the Try class, which _catches_ thrown errors, these methods have been rewritten to _not_ throw and natively return an appropariate Result.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#results_helpers -->
```java
final Result<Foo> nonNull = Results.requireNonNull(new Foo());

// Ok(42)
final IntResult parsedI = Results.parseInt("42");
final LongResult parsedL = Results.parseLong("42");
final Result<Integer> decodedI = Results.decodeInt("0x2A");
final Result<Long> decodedL = Results.decodeLong("0x2A");

// Err
final IntResult badI = Results.parseInt("zzz");
final LongResult badL = Results.parseLong("zzz");
final Result<Integer> badDI = Results.decodeInt("zzz");
final Result<Long> badDL = Results.decodeLong("zzz");
```

---

### Tool: `Either<L, R>`

**How it improves your code.** `Either` is a semantics-neutral sum type — "left or right, both equally valid." Use it when neither side is an error (for example, a distance expressed in kilometers or inches). It is nearly a mirror of `Result`: `Left`/`Right` instead of `Err`/`Ok`, with `mapLeft`, `mapRight`, `reduce`, `swap`, and `Lefts`/`Rights` stream companions.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#either_usage -->
```java
// An export job runs either at a specific instant or on a recurring weekday.
// Both alternatives are equally valid — this is a sum type, not error handling.
final Either<Instant, DayOfWeek> schedule = Either.right(DayOfWeek.WEDNESDAY);

// Compute the next run time regardless of which alternative we have.
final Instant now = Instant.now();
final Instant nextRun = schedule.reduce(
    instant -> instant.isAfter(now) ? instant : now.plusSeconds(86_400),
    day -> LocalDate.now()
        .with(TemporalAdjusters.nextOrSame(day))
        .atStartOfDay()
        .toInstant(java.time.ZoneOffset.UTC)
);

// Pattern match to describe the schedule
final String description;
if (schedule instanceof Either.Left<Instant, DayOfWeek> left) {
    final Instant instant = left.value();
    description = "One-time export at " + instant;
} else if (schedule instanceof Either.Right<Instant, DayOfWeek> right) {
    final DayOfWeek dayOfWeek = right.value();
    description = "Recurring export on " + dayOfWeek;
} else {
    throw new IllegalStateException("Not possible, but required until Java21+");
}
System.out.println(description);

// Same thing with a reduce
final String sameDescription = schedule.reduce(
        instant -> "One-time export at " + instant,
        dayOfWeek -> "Recurring export on " + dayOfWeek);
System.out.println(sameDescription);

// Side effect: log the schedule details, returning the Either unmodified
schedule.use(
    instant -> System.out.println("Scheduled at: " + instant),
    day -> System.out.println("Recurring on: " + day)
);

```

`Either` is not heavily documented; the `Result` documentation applies almost verbatim (Left ≈ Err, Right ≈ Ok).

**TODO** — confirm any behavioral differences between `Either` and `Result` beyond naming (e.g. `of(...)`, `toRightIf`/`toLeftIf`, `swap`).

---

### Tool: `ResultBatch<OK>`

**How it improves your code.** `ResultBatch` is a product type (it holds both errors and successes at once), unlike the sum-type `Result`. It is produced by `Result.batch()` (or the primitive equivalents) and lets you "validate everything and report every failure" instead of stopping at the first error.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_batch_from_parts -->
```java
// Validate multiple path parts, collecting every error before deciding success.
final String path = "/home/user/Documents/report.txt";
final List<String> parts = List.of(path.split(
        Pattern.quote(File.separator)));

final Result<Path> validated = parts.stream()
    .map(Result::ok)
    .map(Oks.failIf(
            String::isBlank,
            err -> AnyError.from("path part must not be blank")))
    .map(Oks.failIf(
        part -> part.contains(".."),
        err -> AnyError.from("path part cannot contain '..'")))
    // ...
    .collect(Result.batch())
    .reduce((errs, oks) -> errs.isEmpty()
        ? Result.ok(Path.of(path))
        : AnyError.joined(errs).fail());
```

Group tasks in a transaction and only commit if no errors occurred.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_batch_job_pattern -->
```java
// Collect a batch of file task results, then either report all errors or
// keep the successful ones.
List<Result<Foo>> tasks = List.of(
    Result.ok(new Foo("task-1")),
    Result.err("file not found"),
    Result.ok(new Foo("task-2")),
    Result.err("permission denied")
);

final ResultBatch<Foo> batch = tasks.stream().collect(Result.batch());

if (batch.hasErrors()) {
    // Rollback: report all errors, drop the successes
    batch.oks().forEach(Foo::rollback);
    final Result<List<Foo>> aborted = AnyError
            .joined(batch.errors()).fail();
} else {
    // Commit: all succeeded, use the oks
    final Result<List<Foo>> committed = Result.ok(batch.oks());
}

// Partial success: keep both successes and errors separately
batch.oks().forEach(Foo::doFooThings);
batch.errors().forEach(err ->
        System.err.println("Error: " + err.message()));
```

Calling `reduce` on a batch allows you to operate on both successes and failures.  Calling `fold` will turn the batch into a result, and reduce will take two separate lambdas, one for success and one for failure.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_batch_http_response -->
```java
final HttpResponse response = getClientFoos().stream()
        .map(Foo::updateState)
        .map(foo -> foo.isStateValid()
                ? Result.ok(foo)
                : Result.<Foo>err(foo.name() + " is invalid"))
        .collect(Result.batch())
        .fold()
        .reduce(errs -> new HttpResponse().code(400).entity(
                "The following errors were encountered fulfilling "
                        + "your request.  Please fix and try again: "
                        + errs.message()),
                oks -> new HttpResponse().code(200).entity(oks));
```


`ResultBatch` also offers `mapErrs`, `mapOks`, `append`, and `size()`.

---

### Tool: `ResultFold`

**How it improves your code.** While `ResultBatch` aggregates a homogeneous stream of `Result<T>` values, parsing or validating an object typically produces several *heterogeneous* results—mixing `Result<T>`, `IntResult`, `LongResult`, `DoubleResult`, and `VoidResult`. Chaining them with `flatMap` stops at the first failure, forcing callers to fix one error at a time.

`ResultFold` lets you validate every field up front and report all errors together while keeping primitive results unboxed and avoiding unsafe extraction. Register each result with `fold.add(...)` to receive a typed slot (`Slot<T>`, `IntSlot`, `LongSlot`, `DoubleSlot`; `VoidResult` returns `void`). Calling `fold.finish()` seals the fold and returns `Result<ResultFold.AllOk>`—either an `Err` containing all accumulated errors, or an `Ok` carrying an `AllOk` witness token that unlocks every slot via `oks.get(slot)`:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_fold_from_map -->
```java
public record UserProfile(
        UUID id,
        String username,
        int age,
        double score,
        Optional<LocalDate> renewalDate) {

    private static Result<String> field(final Map<String, String> fields, final String key) {
        final String val = fields.get(key);
        return val == null || val.isBlank()
                ? Result.err("Missing required field '%s'", key)
                : Result.ok(val);
    }

    public static Result<UserProfile> fromFields(final Map<String, String> fields) {
        final ResultFold fold = ResultFold.create();
        final ResultFold.Slot<UUID> id = fold.add(
                field(fields, "id").flatMap(Try.toMap(UUID::fromString)));
        final ResultFold.Slot<String> username = fold.add(
                field(fields, "username")
                        .failIf(u -> u.length() < 3, u -> AnyError.from("username must be at least 3 chars")));
        final ResultFold.IntSlot age = fold.add(
                field(fields, "age")
                        .flatMapToInt(Results::parseInt)
                        .failIf(a -> a < 0, a -> AnyError.from("age must be non-negative")));
        final ResultFold.DoubleSlot score = fold.add(
                field(fields, "score").flatMapToDouble(Try.toMapToDouble(Double::parseDouble)));
        final ResultFold.Slot<Optional<LocalDate>> renewalDate = fold.add(
                fields.containsKey("renewalDate")
                        ? field(fields, "renewalDate")
                                .flatMap(Try.toMap(LocalDate::parse))
                                .map(Optional::of)
                        : Result.ok(Optional.empty()));
        fold.add(fields.containsKey("acceptedTerms")
                ? VoidResult.ok()
                : VoidResult.err("Terms must be accepted"));

        return fold.finish().flatMap(oks -> {
            if (oks.get(age) < 18 && oks.get(score) > 100.0) {
                return Result.err("Score exceeds maximum allowed for minors");
            }
            return Result.ok(new UserProfile(
                    oks.get(id),
                    oks.get(username),
                    oks.get(age),
                    oks.get(score),
                    oks.get(renewalDate)));
        });
    }
}
```

Because `finish()` returns a regular `Result<ResultFold.AllOk>`, you can chain `.map(oks -> ...)` to build the target object, `.flatMap(oks -> ...)` for cross-field validation that can itself fail, or pattern-match it directly as an escape hatch.

---

### Tool: Specialized results — `IntResult`, `LongResult`, `DoubleResult`, `VoidResult`

**How it improves your code.** The primary class is `Result<OK>` (documented above). The specialized variants are primitive-specialized copies that avoid boxing when your value is `int`, `long`, `double`, or `void`:

| Primary | Specialized | OK type | `Ok.value()` returns | `opt()` returns |
|---------|-------------|---------|----------------------|-----------------|
| `Result<OK>` | `IntResult` | `int` | `int` | `OptionalInt` |
| `Result<OK>` | `LongResult` | `long` | `long` | `OptionalLong` |
| `Result<OK>` | `DoubleResult` | `double` | `double` | `OptionalDouble` |
| `Result<OK>` | `VoidResult` | (none) | — | — |

Each has `ok(...)`, `err(...)`, `map(...)`, `mapErr(...)`, `flatMap(...)`, `flatRecover(...)`, `ifOk(...)`, `ifErr(...)`, `reduce(...)`, `consume(...)`, plus `boxed()` (back to `Result<boxed>`) and `mapToObj(...)` (to an object `Result`). `IntResult` also has `mapToLong` / `mapToDouble` / `mapToInt`; `LongResult`/`DoubleResult` have the analogous conversions.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#int_result -->
```java
final IntResult r = IntResult.ok(7);

// primitive-aware mapping (no boxing)
final IntResult doubled = r.map(i -> i * 2);

// convert back to object Result
final Result<Integer> boxed = r.boxed();
final Result<String> asObj = r.mapToObj(i -> "num=" + i);

// Err conversions preserve the error
final IntResult.Err err = IntResult.err("bad");
final LongResult longErr = err.intoLong();
if (!(longErr instanceof LongResult.Err asErr
        && "bad".equals(asErr.value().message()))) {
    throw new AssertionError();
}
```

`VoidResult` has no value on success.  You could think of it as an Optional<AnyError>, where empty indicates success.  Using a Result provides semantics that Optional doesn't, i.e., you don't need to look at documentation to understand what the return type means.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#void_result -->
```java
final VoidResult resResourceClose = Try.to(resource::close);

resResourceClose.ifOk(() -> System.out.println("Success"));
resResourceClose.ifErr(e -> System.err.println("Failed to close resource: " + e.message()));
// equivalently:
resResourceClose.consume(
        err -> System.err.println("Failed to close resource: " + err.message()),
        () -> System.out.println("Success"));

// failIf on VoidResult uses BooleanSupplier / Supplier<AnyError>
final VoidResult checked = resResourceClose
    .failIf(resourceFile::exists,
            () -> AnyError.from("Close should have deleted the file"));
```

Each specialized result has its own `Errs`/`Oks` companions (`IntResult.Errs`, `IntResult.Oks`, …), typed to the primitive functional interfaces (`IntPredicate`, `IntConsumer`, `IntUnaryOperator`, …).

**TODO** — document the `mapToInt`/`mapToLong`/`mapToDouble` conversion matrix fully.

---

### Tool: `AnyError`

**How it improves your code.** Every `Result` carries an `AnyError`, never a raw exception. This means the error value is inspectable and composable without reaching into stack traces. Implementations:

Errors can be reported in many forms.  Exceptions are the traditional error reporting mechanism.  Others are domain specific, for example, an HTTP library might package a response with a status code.  Often, a message is written to a log and a sentinal (null) value returned.  Instead of adding another generic parameter to Result for the error type, resulting in less compatible APIs (e.g., I was given a string error message, but I'm supposed to return an Exception error; but it doesn't make sense to build a stack trace just to report this error).  Therefore we package the error into an AnyError interface.  This interface is available for overriding, so your library could define their own domain specific types.  The default implementations cover most common errors:

* `StringError` — a plain message (supports `String.format`-style args).
* `ExceptionError<E>` — wraps a caught `Exception`.
* `EnumError<E>` — wraps an enum constant.
* `ErrorList` — joins multiple `AnyError`s, messages separated by `\n`.

The only required method is `message()`.  For a `StringError`, the message is simply the formatted string.  For an `ExceptionError`, it is the result of calling `getMessage()` on the exception.  For the `EnumError`, it is the name of the enum constant.  For ErrorList, it calls `message()` on each contained message and joins them with a newline.

Note that we do not implement a `Throwable`Error.  This is because instances of `Throwable` are supposed to represent critical errors that should typically bring the JVM down, for example, an `OutOfMemoryError`.  It is unfortunate that some code will abuse the `Throwable` class, and if you need to support reporting a Throwable, you have two options.  Either create a new RuntimeException wrapping the non-critical Throwable, or define your own AnyError modeled after the `ExceptionError<E>`.

Typically you wouldn't operate on AnyErrors directly, so the following examples are somewhat contrived, but they illustrate the functionality available.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#any_error -->
```java
// From a string
final AnyError a = AnyError.from("something went wrong");
final AnyError b = AnyError.from("code %d, '%s' not found",
        404, "client_requested_file");

// From an exception
final AnyError c = AnyError.from(new NumberFormatException("not a number"));

// Join several errors into one
final AnyError combined = a.join(b).join(c);
final String msg = combined.message();

// Turn any AnyError into an Err Result
final Result<String> fail = a.fail();

if (c instanceof AnyError.ExceptionError<?> x) {
    x.error().printStackTrace();
} else if (c instanceof AnyError.EnumError<?> e
        && e.error() instanceof DomainError de) {
    de.doDomainSpecificLogging();
} else {
    System.err.println(c.message());
}
// Only possible with Java21+ or 17 with preview-enabled
switch (c) {
    case AnyError.ExceptionError<?> x -> x.error().printStackTrace();
    case AnyError.EnumError<?> e -> {
        if (e.error() instanceof DomainError de) {
            de.doDomainSpecificLogging();
        } else {
            System.err.println(e.message());
        }
    }
    default -> System.err.println(c.message());
}
/* // Only possible with Java21+
switch (c) {
    case AnyError.ExceptionError<?> x -> x.error().printStackTrace();
    case AnyError.EnumError<?> e when e.error() instanceof DomainError de ->
            de.doDomainSpecificLogging();
    default -> System.err.println(c.message());
}
*/
```

`except()` is the bridge back to throwable code — useful with `Try`, where the error is guaranteed to be an `ExceptionError` but that cannot be expressed in the type system.

---

## Project: `javafn-tuples`

### Why

Tuples were extracted from core `javafn` because they solve a different problem: readable, immutable data carriers for stream pipelines. Instead of creating a one-off record or a parallel array every time you need to pass two or three related values through a stream, you use a `Pair`, `Trio`, or `Quad`. They are code-generated, so primitive-specialized variants exist for every common combination of `int`/`long`/`double`/object elements.

---

### Tool: `Pair`, `Trio`, `Quad`

**How it improves your code.** `Pair<V1, V2>` is the primary documented tuple; `Trio` and `Quad` are the same shape with three and four elements. Records are immutable, and every "mutation" returns a new instance.

```java
import org.javafn.tuples.Pair;
import org.javafn.tuples.Pairs;

Pair<Integer, String> pair = Pair.of(42, "answer");

Integer first  = pair.v1();   // 42
String  second = pair.v2();   // "answer"

// "Setters" return a new pair
Pair<Integer, String> updated = pair.v1(43);   // Pair.of(43, "answer")

// Predicates
boolean both    = pair.matches((i, s) -> i == 42 && s.equals("answer"));
boolean firstOk = pair.matches1(i -> i == 42);
boolean secondOk= pair.matches2(s -> s.equals("answer"));

// Side effects (peek returns this; consume returns void)
pair.peek((i, s) -> System.out.println(i + " = " + s));
pair.peek1(i -> System.out.println("first: " + i));
pair.peek2(s -> System.out.println("second: " + s));
pair.consume((i, s) -> { /* ... */ });

// Mapping
String combined  = pair.map((i, s) -> i + " " + s);
Pair<Integer, String> mapped1 = pair.map1(i -> i * 2, (i, s) -> s);
Pair<Integer, String> mapped2 = pair.map2(s -> s + "!", (i, s) -> i);

// Promote to Trio
Trio<Integer, String, Boolean> trio = pair.toTrio(true);
```

**Companion `Pairs`** — static helpers that return functions, for streams:

```java
stream.of(pair1, pair2)
    .map(Pairs.map((i, s) -> i + s.length()))
    .filter(Pairs.matches1(i -> i > 0))
    .peek(Pairs.peek((i, s) -> System.out.println(i)))
    .forEach(System.out::println);
```

`Trio`/`Quad` and their companions `Trios`/`Quads` add `matches1`/`matches2`/`matches3`, `peek1`/`peek2`/`peek3`, `map1`/`map2`/`map3`, etc.

**TODO** — the docs say `Trio` and `Quad` "are not documented so we don't run the risk of them getting out of sync." Decide whether to expand their docs or keep the `Pair`-only policy.

---

### Tool: Primitive-specialized tuples

**How it improves your code.** Because tuples are code-generated, there are variants for every combination of `int`/`long`/`double`/object elements: `IntPair`, `LongPair`, `DoublePair`, `ObjIntPair`, `IntObjPair`, `ObjDoublePair`, … These behave exactly like `Pair`; only the element types and the functional interfaces they accept differ (e.g. `IntPair` uses `IntPredicate`, `IntUnaryOperator`, etc.).

```java
import org.javafn.tuples.IntPair;
import org.javafn.tuples.Pairs;

IntPair ip = IntPair.of(1, 2);
int sum    = ip.map((a, b) -> a + b);              // 3
IntPair inc= ip.map1(i -> i + 1);                  // IntPair(2, 2)
```

**TODO** — confirm the complete list of generated primitive tuple types and their package (`org.javafn.tuples`).

---

### Tool: `Index<V2>`

**How it improves your code.** `Index<V2>` is a `(int, V2)` pair — Rust's `enumerate` / Python's `enumerate`. The first element is an increasing counter starting at 0, so you can tag stream elements with their position without managing a mutable index variable.

```java
import org.javafn.tuples.Index;
import org.javafn.tuples.Pairs;

// Inline: transform each element into an Index
Stream<Index<UUID>> indexed =
    Stream.generate(UUID::randomUUID).limit(100)
        .map(Pairs.index());   // Function<T, Index<T>>

// Wrapper: index an entire stream
Stream<Index<UUID>> indexed2 =
    Pairs.index(Stream.generate(UUID::randomUUID).limit(100));

int i     = index.i();         // the counter
UUID value= index.v2();        // the element
```

`Index.over(stream)` and `Index.each()` return a function that tags elements with an incrementing counter. `Index.eachAs(fn)` combines indexing with mapping the counter to another type.

```java
someStream
    .map(Pairs.index())                         // Index
    .peek(Indexed.peek((i, item) ->
        System.out.println("Completing item " + i)));
```

**TODO** — `Index.over()` / `Index.each()` use a mutable `StreamIndexer` counter — not safe for parallel streams. Document the constraint and show the correct usage.

**TODO** — clarify the relationship between `org.javafn.tuples.Index` and the `Indexed` name used elsewhere.

---

### Tool: Array operations — `chunks`, `windows`, `zip`, `partition`

**How it improves your code.** Available on the companions (`Pairs`, `Trios`, `Quads`) for object arrays and primitive streams/arrays, these let you reshape sequences without manual index arithmetic.

```java
import org.javafn.tuples.Pair;
import org.javafn.tuples.Pairs;

// chunks: group an array into non-overlapping pairs
UUID[] uuids = ...;
Stream<Pair<UUID, UUID>> chunks = Pairs.chunks(uuids);            // throws if odd length
Stream<Pair<UUID, UUID>> padded = Pairs.chunks(uuids, null);      // pad the last

// windows: overlapping sliding windows of size 2
Stream<Pair<UUID, UUID>> windows = Pairs.windows(uuids);          // n-1 windows

// zip: pair two streams elementwise
Stream<Pair<Integer, Long>> zipped =
    Pairs.zip(IntStream.range(0, 5), LongStream.range(0, 5));

// partition: split a stream by a predicate
Pair<IntStream, IntStream> split =
    Pairs.partition(IntStream.range(0, 10), i -> i > 5);
// split.v1() -> > 5, split.v2() -> <= 5

// stream: turn a homogeneous tuple back into a stream of its elements
IntStream elements = Pairs.stream(IntPair.of(1, 2));
```

**TODO** — confirm whether `windows` requires at least 2 elements and what it returns for shorter arrays.

---

## Project: `javafn-utils`

### Why

This project holds small utilities that do not fit in core or tuples but are used across a codebase: a searchable placeholder (`ToDo`), programmer-expectation assertions (`Expect`), a self-restarting thread (`RestartingThread`), immutable collection appends (`Data`), a controlled component handle (`Haltable`), and stream conversions (`Iter`).

---

### Tool: `ToDo`

**How it improves your code.** `ToDo` is a compile-time placeholder that throws at runtime. Unlike `// TODO` comments, which accumulate forever, usages of the `ToDo` class are searchable, so you can find unfinished work reliably.

```java
import org.javafn.utils.ToDo;

public List<String> notYetImplemented() {
    return ToDo.TODO("wire up the real data source");   // throws ToDoException
}

class Demo {
    private final ToDo todo = new ToDo();   // construction does not throw
    public String get() { return todo.todo("not implemented"); } // throws
}
```

---

### Tool: `Expect`

**How it improves your code.** `Expect` expresses expectations the compiler cannot guarantee — for example, that an `Optional` is present even though the type system does not know it. The generated exceptions carry the suffix "this is likely a programming error," so they are suitable only for conditions that should be unreachable.

```java
import org.javafn.utils.Expect;

// Throw an IllegalStateException with a helpful message
throw Expect.unmet("the list should have exactly one element here");

// Deferred form
IllegalStateException ex = Expect.that("unreachable branch");

// Guard a condition
Expect.that(() -> index >= 0, "index must be non-negative");

// Optional.orElseThrow when you know it's present
String v = optional.orElseThrow(Expect.optionalPresent());

// Private constructor for static-only classes
private Utils() { Expect.staticConstructorNotCalled(this.getClass()); }
```

---

### Tool: `RestartingThread`

**How it improves your code.** A `Thread` that restarts itself when its uncaught exception handler fires, driven by a `ThreadContext`. Use it when you need a background worker that should survive transient failures.

```java
import org.javafn.utils.RestartingThread;

RestartingThread.ThreadContext ctx = new RestartingThread.ThreadContextImpl(
    "worker", () -> running
) {
    @Override public void run() { /* work */ }
    @Override public void onThreadInstanceChanged(RestartingThread newInstance, Throwable cause) {
        // thread restarted after an exception
    }
    @Override public void onThreadInstanceExited(Throwable cause) {
        // thread exited because isRunning() returned false
    }
};

new RestartingThread(ctx); // starts and self-restarts on uncaught exceptions
```

**TODO** — add a realistic production example (e.g. wiring into `Runtime.addShutdownHook`).

---

### Tool: `Data`

**How it improves your code.** Immutable "append" helpers for `List`, `Set`, `Map`, and arrays. Originals are not modified; results are unmodifiable copies.

```java
import org.javafn.utils.Data;

List<String> copy     = Data.append(list, "extra");
Map<String, Integer> m2 = Data.append(map, "key", 42);
int[] arr2            = Data.append(new int[]{1, 2}, 3);
```

---

### Tool: `Haltable<C>`

**How it improves your code.** A handle that exposes a `component()` and a one-shot `halt()` without putting cleanup in the component's public API. Intended for a single owner (e.g. a shutdown hook).

```java
import org.javafn.utils.Haltable;

Haltable<MyManager> handle = new Haltable<>(manager, manager::shutdown);
MyManager m = handle.component();
handle = handle.halt();   // runs shutdown; component() now returns null
```

`halt()` is one-shot and not threadsafe.

---

### Tool: `Iter`

**How it improves your code.** Turns `Iterable`/`Iterator` into `Stream`s — the boilerplate to do this is painful enough to warrant a dedicated method.

```java
import org.javafn.utils.Iter;

Stream<String> fromIterable = Iter.toStream(iterable);
Stream<String> fromIterator = Iter.toStream(iterator);   // consumes the iterator
Stream<String> parallel     = Iter.toParStream(iterable);
```

---

## Compatibility and contact

All modules target Java 17 and are bytecode-compatible with Java 17. The core `Result` and tuple APIs are stable within the 1.x / 2.x series; the project is still settling some naming (for example, Scala-flavored `pair._1` is not idiomatic Java), so APIs may evolve under semantic versioning.

**Contact:** email `org.javafn`at`javafn.org`, or open an issue in the relevant repository.

---

<!-- 
Source notes: this guide was assembled from the existing project READMEs
(javafn/main/README.md, javafn-tuples/README.md, javafn-utils/README.md),
the javadoc on the source files, and the test/demo code in each project.
Where the idiomatic usage was unclear, a TODO placeholder was left for the
next round.
-->
