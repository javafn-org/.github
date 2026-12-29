# `java(fn)`

Lightweight Java libraries for explicit error handling, immutable tuples, and everyday functional ergonomics. Zero third-party dependencies, Java 17+.

| Project | Artifact | Current version | Overview |
|---------|----------|-----------------|----------|
| `javafn` (core) | `org.javafn:javafn` | 2.6.0 | Explicit error handling via `Result`, `Failure`, `Try`, `Results`, `ResultBatch`, `ResultFold`, `Either`, and primitive-specialized variants |
| `javafn-tuples` | `org.javafn:javafn-tuples` | 1.1.5 | Immutable, strongly-typed `Pair`, `Trio`, `Quad`, `Index`, primitive specializations, and stream companions |
| `javafn-utils` | `org.javafn:javafn-utils` | 0.2.1 | Lightweight developer ergonomics (`ToDo`, `Expect`, `RestartingThread`, `Data`, `Haltable`, `Iter`) |

## Dependency Setup

**Maven**

```xml
<dependency>
    <groupId>org.javafn</groupId>
    <artifactId>javafn</artifactId>
    <version>2.6.0</version>
</dependency>
<dependency>
    <groupId>org.javafn</groupId>
    <artifactId>javafn-tuples</artifactId>
    <version>1.1.5</version>
</dependency>
<dependency>
    <groupId>org.javafn</groupId>
    <artifactId>javafn-utils</artifactId>
    <version>0.2.1</version>
</dependency>
```

**Gradle**

```gradle
implementation 'org.javafn:javafn:2.6.0'
implementation 'org.javafn:javafn-tuples:1.1.5'
implementation 'org.javafn:javafn-utils:0.2.1'
```

---

## `javafn` (Core)

Instead of hiding failure behind unchecked exceptions or breaking stream pipelines with `try`/`catch`, `javafn` puts failure in the return type: `Result<OK>` is a sealed interface that is either `Result.Ok<OK>` (a non-null value) or `Result.Err<OK>` (a `Failure`).

| When you need to… | Reach for |
|-------------------|-----------|
| Chain fallible steps, short-circuiting on the first failure | `Result` (`map`, `flatMap`, or the escape-hatch pattern) |
| Wrap an exception-throwing JDK or third-party API | `Try` (`toGet`, `to`, `toMap`, `toUse`) |
| Parse numbers or check nulls without exception overhead | `Results` (`parseInt`, `parseLong`, `decode*`, `requireNonNull`) |
| Filter & unwrap a `Stream<Result<T>>` (with optional error logging) | `Stream::mapMulti` + `Oks.extract()` / `Oks.extractOr(...)` |
| Validate a homogeneous stream and collect every error | `ResultBatch` (`Result.batch()`) |
| Validate heterogeneous fields (mixed types/primitives) and collect every error | `ResultFold` (`ResultFold.create()`) |
| Compose, deduplicate, inspect, or log structured errors | `Failure` (`withContext`, `joined`, `findFirst`, `exception`, `exceptionOrNull`) |
| Avoid boxing for `int`, `long`, `double`, or `void` outcomes | `IntResult`, `LongResult`, `DoubleResult`, `VoidResult` |
| Return one of two equally valid alternatives (neither is an error) | `Either<L, R>` |

---

### `Result<OK>`

#### Construction

`Result.ok(...)` wraps a non-null value; `Result.err(...)` accepts a message, format string, `Exception`, `List<String>`, or `Failure` (including custom `Failure.CustomFailure` records/enums), as well as formatted contextual overloads `Result.err(exceptionOrFailure, fmt, args...)`:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_creation -->
```java
final Result<Foo> ok = Result.ok(new Foo());
final Result<Foo> err = Result.err("something went wrong");
final Result<Foo> errFmt = Result.err("code %d, '%s' not found", 404, "report.txt");
final Result<Foo> errEx = Result.err(new IllegalStateException("boom"));
final Result<Foo> errEnum = Result.err(DomainError.INVALID_INPUT);

// From a potentially null value (Result.Ok does not allow null)
final Foo maybeNull = null;
final Result<Foo> fromNullable = Result.ofNullable(maybeNull, "missing foo for id %d", 42);

// Type-inference helper when Java infers Result.Ok<T> instead of Result<T>
final Result<Foo> fromOptional = Optional.of(new Foo())
        .map(Result::okRes) // Result<Foo>, not Result.Ok<Foo>
        .orElseGet(() -> Result.err("not present"));
```

> **Type-inference tip:** `Result.ok(x)` returns the concrete record `Result.Ok<T>`, which lets you call `Ok`-specific methods directly—but in chained expressions like `Optional.map(Result::ok).orElseGet(() -> Result.err(...))`, Java infers `Optional<Result.Ok<T>>` and rejects the `Err`. Use `Result::okRes` (or `.res()` on any variant) to widen to `Result<T>`.

#### Inspecting a Result

Pattern-match with `instanceof` to branch safely—the compiler ensures `asOk.value()` and `asErr.value()` are only reachable in their matching branch:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#variant_inspect -->
```java
final Result<Foo> res = doWork();
if (res instanceof Result.Ok<Foo> asOk) {
    final Foo foo = asOk.value();
    foo.doFooThings();
} else if (res instanceof Result.Err<Foo> asErr) {
    final Failure err = asErr.value();
    System.err.println("Oh no! " + err.message());
}
```

When interoperating with `java.util.Optional`, use `opt()` and `optErr()`:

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

Chain operations with `map` (pure transform), `flatMap` (fallible transform), `withContext` (attach context to an error without touching `Ok`), `mapErr`, 2-arg `map(errFn, okFn)`, and `flatRecover`:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#mapping_results -->
```java
final Result<Bar> resBar = doWork()
        .map(Foo::updateState)
        .flatMap(foo -> doWork(foo))
        .withContext("while processing request");

// Map errors directly, or transform both variants in one call
final Result<String> summary = resBar
        .mapErr(err -> err.withContext("summary"))
        .map(err -> err, Bar::toString);

// Recover with a fallback operation that can itself fail
final Result<Bar> maybeRecovered = resBar.flatRecover(err -> {
    if (err.findFirst(DomainError.class).filter(DomainError.FOO_NOT_FOUND::equals).isPresent()) {
        return doWork(new Foo("Try again with good Foo"));
    }
    return Result.err(err);
});
```

Cross-type conversions (`mapToInt`/`Long`/`Double`, `flatMapToInt`/`Long`/`Double`/`Void`) transition directly to specialized results without boxing—see [Specialized results](#specialized-results--intresult-longresult-doubleresult-voidresult).

#### Early Returns & Escape Hatches

In multi-step methods where nested `flatMap`s get unwieldy, isolate each intermediate `Result` in a block, return early on `Err` with `.into()`, and bind the unwrapped value for the rest of the method. Because Java 17 does not treat `if`/`else if` on a sealed interface as exhaustive for definite assignment, finish with `Expect.exhaustiveMatchOnSealedType(...)`:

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

In Java 21+, pattern-matching `switch` makes this even tighter (and needs no `default` branch):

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

`Err.into()` (along with `intoInt()`, `intoLong()`, `intoDouble()`, and `intoVoid()`) adapts the error's expected `OK` type without changing the underlying `Failure`. Because `withContext` and `mapErr` return the covariant `Err` variant, you can attach context directly in an early return (`return asErr.withContext("loading %s", id).into();`).

#### Side Effects & Consumption

`ifOk` and `ifErr` run side effects and return the `Result` unchanged:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#side_effects_ifok_iferr -->
```java
final Result<Foo> res = Result.ok(new Foo());

final Result<Foo> updated = res
        .ifOk(v -> System.out.println("Ok: " + v))
        .ifErr(e -> System.err.println("Err: " + e.message()))
        .map(Foo::updateState);
```

`consume(errFn, okFn)` handles both outcomes as a terminal side effect; `reduce(errFn, okFn)` collapses both branches into a single return value:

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

`filter` returns `true` for `Err` or a matching `Ok` (`||` semantics), while `isOkAnd` requires both `Ok` and a matching predicate (`&&` semantics). `filterErr` and `isErrAnd` mirror them on the error side:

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

`recoverIf(predicate, err -> okVal)` turns a matching error directly into a pure `OK` value; when the fallback can itself fail, use `flatRecover(err -> Result<OK>)` instead (the same distinction as `map` vs `flatMap`):

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#recover_if -->
```java
final IntResult recovered = IntResult.err("parse failed")
        .recoverIf(
            e -> e.message().contains("parse"),
            e -> 0);
```

`failIf` / `failIfMsg` / `failIfEx` do the reverse—turning an `Ok` into an `Err` when a predicate matches:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#fail_if -->
```java
final Result<Foo> checked = Result.ok(new Foo("hello"))
        .failIf(
            not(Foo::isStateValid),
            foo -> Failure.from("validation failed"));
```

#### Stream Companions: `Result.Oks` and `Result.Errs`

Inside Java streams, `Result.Oks` and `Result.Errs` remove repetitive `res -> res.map(...)` wrappers. To filter and unwrap a `Stream<Result<T>>` in one step (optionally logging or handling each dropped element), pair `Stream::mapMulti` with `Oks.extract()` / `Oks.extractOr(...)` or `Errs.extract()` / `Errs.extractOr(...)`:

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
final List<Failure> errors = randomResults().stream()
        .mapMulti(Result.Errs.extract())
        .toList();
```

Combining `Oks` and `Errs` helpers keeps transform, validation, error enrichment, and extraction in one pipeline:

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
                foo -> Failure.from("invalid state")))
        .mapMulti(Oks.extractOr(e -> {
            if (e.message().contains("fatal")) {
                System.err.println(e);
            } else {
                System.out.println(e);
            }
        }))
        .toList();
```

Primitive companions (`IntResult.Oks`, `LongResult.Oks`, `DoubleResult.Oks`) provide matching `extract()` / `extractOr(...)` helpers for `mapMultiToInt`, `mapMultiToLong`, and `mapMultiToDouble` so streams stay unboxed end to end. To collect *all* successes and errors instead of discarding one side, see [`ResultBatch`](#resultbatchok).

---

### `Try`

`Try` bridges exception-throwing APIs into `Result`s, which is especially helpful inside streams where checked exceptions aren't allowed in lambdas. It catches `Exception` (not `Error`/`Throwable`) and wraps it in a `Failure.ExceptionFailure`:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#try_usage -->
```java
// Execute a throwing supplier -> Result<T>
final Result<String> contents = Try.toGet(() -> Files.readString(configPath));
final Result<Bar> maybeBar = Try.toGet(resource::readFoo)
        .map(Foo::safeBarGenerate);

// Execute a throwing runnable -> VoidResult
final VoidResult maybeFlushed = Try.to(resource::flush);

// Wrap a throwing function for use in streams or flatMap
final List<String> rawUris = List.of("https://javafn.org", "not a uri", "https://example.com");
final ResultBatch<URI> uris = rawUris.stream()
        .map(Try.toMap(URI::create))
        .collect(Result.batch());

// Primitive variants avoid boxing
final List<Path> files = List.of(configPath);
final LongResultBatch sizes = files.stream()
        .map(Try.toMapToLong(Files::size))
        .collect(LongResult.batch());
```

`Try.toUse(ThrowingConsumer)` is the stream-friendly counterpart to `Try.to(ThrowingRunnable)`:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#try_to_use -->
```java
final long failedCloses =
        getClientFoos().stream()
        .map(Foo::open)
        .map(Try.toUse(Closeable::close))
        .filter(VoidResult::isErr)
        .count();
```

Full `Try` method family:

| Form | Object | Primitive / Void variants |
|------|--------|---------------------------|
| Immediate supplier | `Try.toGet(supplier)` → `Result<T>` | `toGetInt`, `toGetLong`, `toGetDouble` |
| Immediate runnable | `Try.to(runnable)` → `VoidResult` | — |
| Stream consumer | `Try.toUse(consumer)` → `Function<T, VoidResult>` | — |
| Stream mapper | `Try.toMap(fn)` → `Function<I, Result<O>>` | `toMapToInt`/`Long`/`Double`, `toMapFromInt`/`Long`/`Double` |

Because `Try` catches any `Exception`, if you need to handle or recover from specific exception types, inspect the caught exception via `flatRecover`/`recoverIf` (for example, `err.findException(NoSuchFileException.class).isPresent()` or `err instanceof Failure.ExceptionFailure x && x.error() instanceof ...`).

---

### `Results`

Unlike `Try`, which catches thrown exceptions, `Results` reimplements common JDK parsing and null-checking helpers to return `Result` directly—avoiding the cost of throwing and building stack traces on bad input:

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

Also includes `requireNonNull(val, variableName)`, radix and `CharSequence` slice overloads of `parseInt`/`parseLong`, and `parseUnsignedInt`/`parseUnsignedLong`.

---

### `ResultBatch<OK>`

A `ResultBatch` is a product type holding *both* `errors()` and `oks()` collected from a homogeneous stream via `Result.batch()`. Use it when you want to report every failure rather than stopping at the first:

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#result_batch_from_parts -->
```java
// Validate multiple path segments, collecting every error before deciding success.
final String relativePath = "home/user/Documents/report.txt";
final List<String> parts = List.of(relativePath.split(
        Pattern.quote(File.separator)));

final Result<Path> validated = parts.stream()
    .map(Result::ok)
    .map(Oks.failIf(
            String::isBlank,
            part -> Failure.from("path part must not be blank")))
    .map(Oks.failIf(
        part -> part.contains(".."),
        part -> Failure.from("path part cannot contain '..'")))
    // ...
    .collect(Result.batch())
    .reduce((errs, oks) -> errs.isEmpty()
        ? Result.ok(Path.of(relativePath))
        : Failure.joined(errs).fail());
```

Inspect `hasErrors()` (or `isOnlyOks()`, `isOnlyErrors()`, `hasBoth()`, `hasOks()`) to decide between transactional rollback and partial success:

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
    final Result<List<Foo>> aborted = Failure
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

`batch.reduce((errs, oks) -> ...)` handles both lists in a single `BiFunction`, whereas `batch.fold()` converts the batch into a `Result<List<OK>>` (joining all errors if any failed) so you can finish with `Result.reduce(errFn, okFn)`:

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

`ResultBatch` also provides `empty()`, `of(...)`, `append`, `map(errFn, okFn)`, `mapErrs`, `mapOks`, `consume`, `errorCount()`, `errorCounts()`, `joinedError()`, and `size()`. Identical failures are deduplicated at collection time (`errorCounts()` preserves insertion order and counts; `joinedError()` / `fold()` format repeated failures with `(xN)`). Primitive batches (`IntResultBatch`, `LongResultBatch`, `DoubleResultBatch`) store unboxed arrays (`int[]`/`long[]`/`double[]`, folding to `Result<int[]>` etc. and supporting `mapOksToObjs`), and `VoidResultBatch` tracks `okCount` and folds to `VoidResult`.

---

### `ResultFold`

While `ResultBatch` aggregates a homogeneous stream of `Result<T>` values, parsing or validating an object typically produces several *heterogeneous* results—mixing `Result<T>`, `IntResult`, `LongResult`, `DoubleResult`, and `VoidResult`. Chaining them with `flatMap` stops at the first failure, forcing callers to fix one error at a time.

`ResultFold` collects every field's error up front while keeping primitive results unboxed and avoiding unsafe extraction. Register each result with `fold.add(...)` to receive a typed slot (`Slot<T>`, `IntSlot`, `LongSlot`, `DoubleSlot`; `VoidResult` returns `void`). Calling `fold.finish()` seals the fold and returns `Result<ResultFold.AllOk>`—either an `Err` containing all accumulated errors, or an `Ok` carrying an `AllOk` witness token that unlocks every slot via `oks.get(slot)`:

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
                        .failIf(u -> u.length() < 3, u -> Failure.from("username must be at least 3 chars")));
        final ResultFold.IntSlot age = fold.add(
                field(fields, "age")
                        .flatMapToInt(Results::parseInt)
                        .failIf(a -> a < 0, a -> Failure.from("age must be non-negative")));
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

Because `finish()` returns a regular `Result<ResultFold.AllOk>`, you can chain `.map(oks -> ...)` to construct the target object, `.flatMap(oks -> ...)` for cross-field validation that can itself fail, or pattern-match it directly as an escape hatch.

---

### Specialized results — `IntResult`, `LongResult`, `DoubleResult`, `VoidResult`

Primitive-specialized counterparts to `Result<OK>` avoid boxing when the success value is `int`, `long`, `double`, or absent (`void`):

| Primary | Specialized | OK type | `Ok.value()` | `opt()` | `boxed()` |
|---------|-------------|---------|--------------|---------|-----------|
| `Result<OK>` | `IntResult` | `int` | `int` | `OptionalInt` | `Result<Integer>` |
| `Result<OK>` | `LongResult` | `long` | `long` | `OptionalLong` | `Result<Long>` |
| `Result<OK>` | `DoubleResult` | `double` | `double` | `OptionalDouble` | `Result<Double>` |
| `Result<OK>` | `VoidResult` | (none) | — | — | — |

Each exposes the same core operations (`ok`, `err`, `map`, `mapErr`, `flatMap`, `flatRecover`, `recoverIf`, `failIf`, `withContext`, `ifOk`, `ifErr`, `reduce`, `consume`, `batch()`), plus cross-type conversions without boxing:

| Source | Pure (`map*`) | Fallible (`flatMap*`) |
|--------|---------------|-----------------------|
| `Result<T>` | `map`, `mapToInt`, `mapToLong`, `mapToDouble` | `flatMap`, `flatMapToInt`, `flatMapToLong`, `flatMapToDouble`, `flatMapToVoid` |
| `IntResult` | `map`, `mapToObj`, `mapToLong`, `mapToDouble` | `flatMap`, `flatMapToObj`, `flatMapToLong`, `flatMapToDouble`, `flatMapToVoid` |
| `LongResult` | `map`, `mapToObj`, `mapToInt`, `mapToDouble` | `flatMap`, `flatMapToObj`, `flatMapToInt`, `flatMapToDouble`, `flatMapToVoid` |
| `DoubleResult` | `map`, `mapToObj`, `mapToInt`, `mapToLong` | `flatMap`, `flatMapToObj`, `flatMapToInt`, `flatMapToLong`, `flatMapToVoid` |
| `VoidResult` | `map(Supplier)`, `mapToInt`, `mapToLong`, `mapToDouble` | `flatMap`, `flatMapToObj`, `flatMapToInt`, `flatMapToLong`, `flatMapToDouble` |

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#int_result -->
```java
final IntResult r = IntResult.ok(7);

// Primitive-aware mapping and cross-type conversion (no boxing)
final IntResult doubled = r.map(i -> i * 2);
final LongResult widened = doubled.mapToLong(i -> i * 1_000L);
final Result<String> formatted = widened.mapToObj(l -> "ms=" + l);

// Box back to Result<Integer> when needed
final Result<Integer> boxed = r.boxed();

// Err conversions preserve the error across specialized result types
final IntResult.Err err = IntResult.err("bad");
final LongResult longErr = err.intoLong();
```

`VoidResult` carries no value on success—essentially a self-documenting alternative to `Optional<Failure>` where success vs. failure is explicit in the type (unlike primitive results, it has no `opt()` or `boxed()`, though `AnyResult.boxed()` returns `Result<VoidResult.Unit>`):

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#void_result -->
```java
final VoidResult resResourceClose = Try.to(resource::close);

resResourceClose.ifOk(() -> System.out.println("Success"));
resResourceClose.ifErr(e -> System.err.println("Failed to close resource: " + e.message()));
// equivalently:
resResourceClose.consume(
        err -> System.err.println("Failed to close resource: " + err.message()),
        () -> System.out.println("Success"));

// failIf on VoidResult uses BooleanSupplier / Supplier<Failure>
final VoidResult checked = resResourceClose
    .failIf(resourceFile::exists,
            () -> Failure.from("Close should have deleted the file"));
```

Each specialized result has its own `Oks` and `Errs` stream companions (`IntResult.Oks`, `IntResult.Errs`, …) typed to primitive functional interfaces (`IntPredicate`, `IntConsumer`, `IntUnaryOperator`, …).

---

### `Failure`

Every `Result.Err` carries a `Failure` instead of adding a second generic error parameter to `Result`. Avoiding `<OK, ERR>` keeps signatures compatible across layers (you never have to synthesize a fake exception stack trace just to return a string message from an API expecting `Exception`). `Failure` is a sealed, composable error tree with a `non-sealed` `CustomFailure` leaf extension point for domain-specific `record`s and `enum`s:

* `StringFailure` — a plain or `String.format`-formatted message.
* `ExceptionFailure` — wraps a caught `Exception` (uses value equality on exception class/message and direct cause class/message for deduplication).
* `CustomFailure` — `non-sealed` `LeafFailure` extension point for immutable domain error types (such as `record`s or `enum`s implementing `Failure.CustomFailure`).
* `ContextualFailure` — attaches a context prefix to an underlying `Failure` (created via `withContext(...)` or `Result.err(cause, fmt, args...)`).
* `FailureSet` — deduplicates and joins multiple `Failure`s (created via `Failure.joined(...)`, `Failure.joining()`, `ResultFold`, or `*ResultBatch`).

#### Formatting & Deduplication

* **Human-readable messages without stack traces:** `message()` formats single-leaf context chains inline (`loading dataset: IOException: disk full`) and nested failure sets with plain ASCII indentation and `- ` bullets, without embedding stack traces.
* **Storage-time deduplication:** Joining or batching repeated failures collapses duplicates at collection time (keeping memory bounded on large homogeneous failure batches) and renders repeat counts as `(xN)` (e.g., `IOException: Connection refused (x1000)`).
* **Tree inspection:** Traverse or query composed failures with `walk()`, `leaves()`, `findFirst(Class)`, `findAll(Class)`, `exceptions()`, and `findException(Class)`.

There is intentionally no `Throwable` failure wrapper: non-`Exception` `Throwable` subclasses (`Error`, e.g., `OutOfMemoryError`) represent fatal JVM failures that should not be swallowed into normal control flow. If a third-party library misuses `Throwable`, either wrap it in a `RuntimeException` or implement a `CustomFailure`.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#any_error -->
```java
// From a string (plain or formatted)
final Failure a = Failure.from("something went wrong");
final Failure b = Failure.from("code %d, '%s' not found",
        404, "client_requested_file");

// From an exception, or a custom Failure leaf (e.g. an enum or record implementing Failure.CustomFailure)
final Failure c = Failure.from(new NumberFormatException("not a number"));
final Failure d = DomainError.INVALID_INPUT;

// Add context or join several errors into one
final Failure contextual = b.withContext("while fetching report");
final Failure combined = Failure.joined(a, contextual, c, d);
final String msg = combined.message();

// Turn any Failure into an Err Result (also failInt/failLong/failDouble/failVoid)
final Result<String> fail = a.fail();

// Inspect specific error implementations when needed
if (c instanceof Failure.ExceptionFailure x) {
    x.error().printStackTrace();
} else if (c instanceof DomainError de) {
    de.doDomainSpecificLogging();
} else {
    System.err.println(c.message());
}
```

#### Logging & Bridging to Exceptions

Both `Failure` and every `Err` variant (`AnyErrVariant`) expose identical exception methods—separating honest observation from explicit throwing conversion:

* `exception()` (`Optional<Exception>`) and `exceptionOrNull()` (`@Nullable Exception`) — return empty/`null` when no real exception occurred, the exact unwrapped `Exception` when 1 occurred, or a stackless `FailureException` carrying the first exception as `cause` and remaining distinct exceptions as `Suppressed` when 2+ occurred.
* `toException()` (`Exception`) and `toRuntimeException()` (`RuntimeException`) — always return a throwable `Exception` / `RuntimeException` (wrapping context or non-exception failures in a `FailureException`) for crossing back into exception-based APIs.

<!-- snips: ../../javafn/main/src/test/java/org/javafn/examples/ExamplesMain.java#failure_exceptions -->
```java
final Result<Foo> res = doWork();
if (res instanceof Result.Err<Foo> asErr) {
    // SLF4J idiom: logger.error(asErr.message(), asErr.exceptionOrNull());
    System.err.println(asErr.message());
    asErr.exception().ifPresent(Throwable::printStackTrace);
}
```

---

### `Either<L, R>`

`Either` is a semantics-neutral sum type—"left or right, both equally valid." Use it when neither side is an error (for example, a schedule expressed as either a one-time `Instant` or a recurring `DayOfWeek`). It mirrors `Result` closely (`Left`/`Right` instead of `Err`/`Ok`), with `mapLeft`, `mapRight`, `reduce`, `swap`, and `Lefts`/`Rights` stream companions:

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
    throw Expect.exhaustiveMatchOnSealedType(Either.class);
}
System.out.println(description);

// Same thing with a reduce
final String sameDescription = schedule.reduce(
        instant -> "One-time export at " + instant,
        dayOfWeek -> "Recurring export on " + dayOfWeek);
System.out.println(sameDescription);

// Terminal side effect: dispatch by variant
schedule.use(
    instant -> System.out.println("Scheduled at: " + instant),
    day -> System.out.println("Recurring on: " + day)
);
```

`Either` follows the same conventions as `Result` (`Left` ≈ `Err`, `Right` ≈ `Ok`).

---

## `javafn-tuples`

Immutable, strongly-typed data carriers (`org.javafn.tuples`) for stream pipelines—letting you pass two, three, or four related values through a pipeline without inventing one-off records or parallel arrays. All tuple types are code-generated Java `record`s, with primitive specializations across `int`, `long`, `double`, and object elements.

---

### `Pair`, `Trio`, `Quad`

`Pair<V1, V2>` is the primary tuple; `Trio<V1, V2, V3>` and `Quad<V1, V2, V3, V4>` follow the same shape with three and four elements. Tuples are immutable records—every wither or transform returns a new instance, and every `mapN` accepts either a single-slot function or an all-slots function so you can reference the other elements while updating one:

<!-- snips: ../../javafn-tuples/src/test/java/org/javafn/examples/ExamplesMain.java#tuple_pair_basics -->
```java
final Pair<UUID, Student> entry = Pair.of(studentId, new Student("Ada Lovelace", "Mathematics", 3.95));

// Record accessors
final UUID    id      = entry.v1();
final Student student = entry.v2();

// Immutable "withers" return a new Pair (and can change a slot's type)
final Pair<UUID, Student>   changedMajor = entry.v2(student.withMajor("Computer Science"));
final Pair<String, Student> byRegistrar  = entry.v1("REG-2026-0042");

// Predicates over all slots or a single slot
final boolean onDeansList = entry.matches((uid, s) -> activeIds.contains(uid) && s.gpa() >= 3.5);
final boolean isActive    = entry.matches1(activeIds::contains);
final boolean honorsGpa   = entry.matches2(s -> s.gpa() >= 3.5);

// Side effects: peek returns this; consume returns void
entry.peek((uid, s) -> auditAccess(uid, s.name()))
     .peek1(uid -> System.out.println("Student ID: " + uid))
     .peek2(s -> System.out.println("Name: " + s.name()))
     .consume(roster::put);

// Mapping: collapse all slots, or transform one slot (with or without seeing the other)
final String label = entry.map((uid, s) -> s.name() + " (" + uid + ")");
final Pair<String, Student> shortId = entry.map1(uid -> uid.toString().substring(0, 8));
final Pair<UUID, String> directoryLine = entry.map2((uid, s) ->
        "%s [%s] — %s".formatted(s.name(), s.major(), uid.toString().substring(0, 8)));

// Promote to a Trio with a value or a BiFunction
final Trio<UUID, Student, Term>     enrolled  = entry.toTrio(Term.FALL_2026);
final Trio<UUID, Student, Standing> evaluated = entry.toTrio((uid, s) -> evaluateStanding(uid, s));
```

Stream companions (`Pairs`, `Trios`, `Quads`) lift every instance operation (`matches*`, `peek*`, `consume`, `map*`, `toTrio`, `toQuad`) into higher-order functions so pipelines stay concise and let you name the destructured elements instead of writing `pair -> pair.map(...)`:

<!-- snips: ../../javafn-tuples/src/test/java/org/javafn/examples/ExamplesMain.java#tuple_pair_pipeline -->
```java
// Carry a config key alongside its optional override through a stream pipeline
final List<String> xmlParams = keys.stream()
        .map(key -> Pair.of(key, lookupOverride(key)))
        .filter(Pairs.matches2(Optional::isPresent))
        .map(Pairs.map2(Optional::get))
        .map(Pairs.map((key, val) -> renderXmlParam(key.name(), val)))
        .toList();

// Two-argument map2 lets you compute the new v2 while still referencing v1
final Map<String, String> resolved = keys.stream()
        .map(key -> Pair.of(key, lookupOverride(key).orElse("default")))
        .map(Pairs.map2((key, val) -> key.flag() ? "true" : val))
        .map(Pairs.map1(ConfigKey::name))
        .collect(Pair.toMap());
```

`Pair` also interoperates directly with `Map` via `Pair.from(Map.Entry)`, the `Pair.toMap()` collector, and `Pairs.consume(BiConsumer)`:

<!-- snips: ../../javafn-tuples/src/test/java/org/javafn/examples/ExamplesMain.java#tuple_pair_map_interop -->
```java
// Convert Map entries into Pairs so filters/transforms use named parameters, then collect back
final Map<UUID, Standing> honorsStanding = roster.entrySet().stream()
        .map(Pair::from)
        .filter(Pairs.matches2(s -> s.gpa() >= 3.5))
        .map(Pairs.map2((id, student) -> evaluateStanding(id, student)))
        .collect(Pair.toMap());

// Or consume Pairs directly into an existing Map or sink
transfers.forEach(Pairs.consume(activeRoster::put));
```

`Trio`/`Quad` and `Trios`/`Quads` extend the same pattern to `matches3`/`matches4`, `peek3`/`peek4`, `map3`/`map4`, and arity promotion (`Pairs.toTrio`, `Trios.toQuad`):

<!-- snips: ../../javafn-tuples/src/test/java/org/javafn/examples/ExamplesMain.java#tuple_trio_quad_pipeline -->
```java
// Grow a Pair -> Trio -> Quad as each pipeline stage attaches context, then collapse back to a Pair
final Map<UUID, SeatAssignment> seats = roster.entrySet().stream()
        .map(Pair::from)
        .map(Pairs.toTrio(seminar))                                                    // (id, student, course)
        .filter(Trios.matches((id, student, course) -> student.gpa() >= course.minGpa()))
        .map(Trios.toQuad((id, student, course) -> assignRoom(course, term)))          // (id, student, course, room)
        .filter(Quads.matches4(room -> room.capacity() > 0))
        .peek(Quads.peek((id, student, course, room) -> logAssignment(id, student, course, room)))
        .map(Quads.map4(room -> room.building() + " " + room.number()))                // swap Room -> String label
        .map(Quads.map((id, student, course, roomLabel) ->
                Pair.of(id, new SeatAssignment(course.code(), roomLabel, lookupAdvisor(student, course)))))
        .collect(Pair.toMap());
```

---

### Primitive-specialized tuples

Code generation provides unboxed variants across every combination of `int`, `long`, `double`, and `Object` in the first two slots (`v1` and `v2`)—16 `Pair` types, 16 `Trio` types, and 16 `Quad` types (for `Trio` and `Quad`, `v3` and `v4` are always generic object types):

- **Homogeneous primitive pairs**: `IntPair`, `LongPair`, `DoublePair`
- **Mixed pairs**: `IntLongPair`, `IntDoublePair`, `LongIntPair`, `LongDoublePair`, `DoubleIntPair`, `DoubleLongPair`, `ObjIntPair<V1>`, `ObjLongPair<V1>`, `ObjDoublePair<V1>`, `LongObjPair<V2>`, `DoubleObjPair<V2>`, and `Index<V2>` (the `(int, Object)` pair)
- **Specialized trios & quads**: same first-two-slot combinations with trailing `Obj` slots (e.g. `IntDoubleObjTrio<V3>`, `ObjLongObjObjQuad<V1, V3, V4>`)

They mirror `Pair` using Java's primitive functional interfaces (`IntPredicate`, `LongUnaryOperator`, etc.) plus generated multi-arg functional interfaces where the JDK lacks one. Companion methods on `Pairs`, `Trios`, and `Quads` encode the first two slot types with `I`, `L`, `D`, and `O` (e.g. `Pairs.mapLO`, `Pairs.matchesII`, `Pairs.mapIO2ToDouble`):

<!-- snips: ../../javafn-tuples/src/test/java/org/javafn/examples/ExamplesMain.java#tuple_primitives -->
```java
// Pure primitive tuple: IntPair (unboxed int, int) for a credit-hour range
final IntPair creditLimits = IntPair.of(12, 18);
final int slack            = creditLimits.map((min, max) -> max - min);   // 6
final IntPair partTime     = creditLimits.map1(min -> min - 6);           // IntPair(6, 18)

// Mixed primitive + object tuples: LongObjPair and ObjIntPair
// Companion methods encode the first two slot types as I/L/D/O (here LO = long, Object)
final List<String> formattedUptimes = Stream.of(
                LongObjPair.of(86_400L, ResponseFormat.COMPACT),
                LongObjPair.of(86_400L, ResponseFormat.VERBOSE))
        .map(Pairs.mapLO((uptimeSec, format) -> switch (format) {
            case COMPACT -> Long.toString(uptimeSec);
            case VERBOSE -> "{\"uptime\": " + uptimeSec + "}";
        }))
        .toList();

// Return a compound (Object, int) result without boxing the seat count
final ObjIntPair<Course> enrollmentCount = ObjIntPair.of(seminar, 24);
final boolean hasStudents = enrollmentCount.matches2(enrolled -> enrolled > 0);

// Transition between object and primitive specializations mid-pipeline
final double totalQualityPoints = enrollments.stream()
        .map(Pairs.map1ToInt(Course::credits))         // Pair<Course, Student> -> Index<Student> (int, Object)
        .map(Pairs.mapIO2ToDouble(Student::gpa))       // Index<Student>        -> IntDoublePair (int, double)
        .mapToDouble(p -> p.map((credits, gpa) -> credits * gpa))
        .sum();
```

---

### `Index<V2>`

`Index<V2>` is the `(int, V2)` pair—analogous to Rust's or Python's `enumerate`—tagging each stream element with a zero-based counter without managing a mutable index variable. It adds `i()` as a readable alias for `v1()`, along with three stream entry points:

- `Index.each()` (alias `Pairs.index()`) — returns a `Function<A, Index<A>>` for inline `.map(...)` mid-pipeline.
- `Index.over(stream)` (alias `Pairs.index(stream)`) — wraps an entire `Stream<A>` into `Stream<Index<A>>`.
- `Index.eachAs(IntFunction<R>)` — maps the running counter directly into another key type, yielding `Function<A, Pair<R, A>>`.

Because `Index<V2>` is the `(int, Object)` pair, its companion helpers on `Pairs` use the `IO` suffix (`Pairs.peekIO`, `Pairs.mapIO2`, `Pairs.consumeIO`, etc.):

<!-- snips: ../../javafn-tuples/src/test/java/org/javafn/examples/ExamplesMain.java#tuple_index -->
```java
// Inline: enumerate elements mid-pipeline with Index.each() (or Pairs.index())
// Index<V2> is the (int, Object) pair, with i() as a readable alias for v1()
final List<Index<Student>> remaining = waitlist.stream()
        .map(Index.each())
        .filter(entry -> entry.i() >= openSeats)
        .toList();

// Wrapper: enumerate an entire stream with Index.over(stream) (or Pairs.index(stream))
// Companion helpers for Index use the IO (int, Object) suffix
Index.over(waitlist.stream())
        .peek(Pairs.peekIO((pos, student) -> logWaitlistPosition(pos, student)))
        .map(Pairs.mapIO2((pos, student) -> "#%d %s".formatted(pos + 1, student.name())))
        .forEach(Pairs.consumeIO((pos, line) -> System.out.println(line)));

// Index.eachAs(fn) maps the running counter directly into a Pair<R, A>
final Map<String, Student> bySeatNumber = waitlist.stream()
        .map(Index.eachAs(i -> "SEAT-" + (i + 1)))     // Stream<Pair<String, Student>>
        .collect(Pair.toMap());
```

> **Sequential streams only:** `Index.each()`, `Index.over(...)`, and `Index.eachAs(...)` are backed by a stateful `StreamIndexer` counter and are not safe for parallel streams.

---

### Sequence operations — `chunks`, `windows`, `zip`, `partition`, `stream`

The companion classes (`Pairs`, `Trios`, `Quads`) also reshape arrays and streams without manual index arithmetic:

- `chunks(array)` / `chunks(array, pad)` — splits an array into non-overlapping tuples (`A[]` on `Pairs`/`Trios`/`Quads`, plus `int[]`, `long[]`, `double[]` on `Pairs`). Without `pad`, throws `IllegalArgumentException` if the array length is not divisible by the arity.
- `windows(array)` — produces overlapping sliding windows of size 2, 3, or 4 (`max(0, length - arity + 1)` elements—empty if the array is shorter than the arity).
- `zip(...)` — combines 2, 3, or 4 streams (`Stream`, `IntStream`, `LongStream`, `DoubleStream`) elementwise, stopping at the shortest stream.
- `Pairs.partition(stream, predicate)` — splits a `Stream`, `IntStream`, `LongStream`, or `DoubleStream` into `Pair<trueStream, falseStream>`. Note that `partition` eagerly drains the input stream into two `Stream.Builder`s.
- `stream(tuple)` — flattens a homogeneous tuple (`Pair<A, A>`, `IntPair`, `DoublePair`, `LongPair`, `Trio<A, A, A>`, `Quad<A, A, A, A>`) back into a stream of its elements.

<!-- snips: ../../javafn-tuples/src/test/java/org/javafn/examples/ExamplesMain.java#tuple_sequences -->
```java
// chunks: turn flat normalized canvas coordinates [x0, y0, x1, y1, ...] into DoublePairs
final List<Point> points = Pairs.chunks(canvasCoords)            // throws if length is odd
        .map(Pairs.mapDD((x, y) -> new Point(x * canvasWidth, y * canvasHeight)))
        .toList();

// Provide a pad value when the array length may not be a multiple of the tuple arity
final List<DoublePair> padded = Pairs.chunks(incompleteCoords, 0.0).toList(); // last pair: (0.5, 0.0)

// windows: overlapping sliding windows of adjacent elements (n - 1 pairs; empty if length < 2)
final List<String> edges = Pairs.windows(vertices)
        .map(Pairs.map((from, to) -> from + " -> " + to))         // "A -> B", "B -> C", "C -> D"
        .toList();

// zip: pair two streams elementwise, stopping at the shorter stream (primitive streams stay unboxed)
final List<String> zipped = Pairs.zip(IntStream.range(0, 3), LongStream.of(10L, 20L, 30L, 40L))
        .map(Pairs.mapIL((i, ts) -> i + "@" + ts))
        .toList();

// partition: eagerly split a stream into Pair<trueStream, falseStream>
final Pair<IntStream, IntStream> split = Pairs.partition(IntStream.range(0, 10), n -> n % 2 == 0);
final int[] evens = split.v1().toArray();
final int[] odds  = split.v2().toArray();

// stream: flatten a homogeneous tuple back into a stream of its elements
final int[] flattened = Stream.of(IntPair.of(1, 2), IntPair.of(3, 4))
        .flatMapToInt(Pairs::stream)
        .toArray();                                              // [1, 2, 3, 4]
```

---

## `javafn-utils`

Small, standalone utilities used across `javafn` projects: searchable placeholders (`ToDo`), invariant assertions (`Expect`), self-restarting background workers (`RestartingThread`), immutable collection appends (`Data`), one-shot component handles (`Haltable`), and stream conversions (`Iter`).

---

### `ToDo`

A compile-time placeholder that throws `ToDoException` at runtime. Unlike `// TODO` comments, usages of `ToDo` are type-checked and easy to locate via IDE references:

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

### `Expect`

Asserts invariants the compiler cannot prove—such as an `Optional` known to be present or an exhaustive `if`/`else if` over a sealed interface in Java 17. Thrown exceptions carry the suffix `"this is likely a programming error"`, so use `Expect` only for unreachable states:

```java
import org.javafn.utils.Expect;

// Throw an IllegalStateException with a helpful message
throw Expect.unmet("the list should have exactly one element here");

// Deferred form (returns Supplier<IllegalStateException>, e.g. for Optional.orElseThrow)
Expect.IllegalStateExceptionSupplier ex = Expect.that("unreachable branch");

// Guard a condition
Expect.that(() -> index >= 0, "index must be non-negative");

// Optional.orElseThrow when you know it's present
String v = optional.orElseThrow(Expect.optionalPresent());

// Exhaustive match fallback on a sealed type in Java 17
throw Expect.exhaustiveMatchOnSealedType(Result.class);

// Private constructor for static-only classes
private Utils() { Expect.staticConstructorNotCalled(this.getClass()); }
```

---

### `RestartingThread`

A `Thread` driven by a `ThreadContext` that automatically restarts itself when an uncaught exception terminates the worker—useful for long-lived background tasks that should survive transient failures:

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

---

### `Data`

Immutable append helpers for `List`, `Set`, `Map`, and arrays—originals are untouched and returned collections are unmodifiable copies:

```java
import org.javafn.utils.Data;

List<String> copy       = Data.append(list, "extra");
Map<String, Integer> m2 = Data.append(map, "key", 42);
int[] arr2              = Data.append(new int[]{1, 2}, 3);
```

---

### `Haltable<C>`

Wraps a component and its shutdown hook so cleanup stays with a single owner (e.g., a shutdown hook) rather than leaking into the component's public API:

```java
import org.javafn.utils.Haltable;

Haltable<MyManager> handle = new Haltable<>(manager, manager::shutdown);
MyManager m = handle.component();
handle = handle.halt();   // runs shutdown and returns null (any retained reference's component() also returns null)
```

`halt()` is one-shot and not threadsafe.

---

### `Iter`

Converts `Iterable` and `Iterator` instances into `Stream`s without `Spliterators` boilerplate:

```java
import org.javafn.utils.Iter;

Stream<String> fromIterable = Iter.toStream(iterable);
Stream<String> fromIterator = Iter.toStream(iterator);   // consumes the iterator
Stream<String> parallel     = Iter.toParStream(iterable);
```

---

## Compatibility and Contact

All modules target Java 17 bytecode and follow semantic versioning within major releases.

For questions or discussions, email `org.javafn`at`javafn.org` or open an issue in the relevant repository.
