# Migrating to async-only execution

This is an upcoming breaking change for the next major release, tracked by
[#801](https://github.com/thomhurst/BDTest/issues/801). Current releases may still
expose `.BDTest()`. The asynchronous patterns below already work with them.

The next major release removes `RunnableStepBuilder.BDTest()` and
`ScenarioOutlineBuilder<TExample>.BDTest()`. Use `BDTestAsync()` or direct `await`.

## Test methods

Change `void` to `async Task`, add `await`, and remove `.BDTest()`:

```csharp
// Before
[Test]
public void Login() => Given(() => User()).When(() => LogIn()).Then(() => LoggedIn()).BDTest();

// After: direct await
[Test]
public async Task Login() => await Given(() => User()).When(() => LogIn()).Then(() => LoggedIn());

// After: explicit execution
[Test]
public async Task LoginExplicitly() => await Given(() => User())
    .When(() => LogIn()).Then(() => LoggedIn()).BDTestAsync();
```

NUnit, xUnit, MSTest, and TUnit support `Task` test methods. Step methods may remain
synchronous. Await any test helpers that now return tasks too.

## Outlines and context helpers

```csharp
[Test]
public async Task Logins() => await ScenarioOutline("Login as <Name>",
    new[] { new { Name = "Alice" }, new { Name = "Bob" } },
    row => Given(() => User(row.Name)).When(() => LogIn()).Then(() => LoggedIn()));

[Test]
public async Task WithSharedState()
{
    await WithContext<MyContext>(context => Given(() => Prepare(context))
        .When(() => Act(context)).Then(() => Verify(context)).BDTestAsync());
}
```

Builders still execute only once. Reusing either entry point on the same chain or
outline throws `AlreadyExecutedException`, including after failure or while the
first execution is running. Create a new chain or outline to execute again;
configured retries remain part of the original execution.

## Synchronization contexts

Scenario execution starts inline, without a scenario-level `Task.Run` boundary.
In the next major release, steps, hooks, retries, and outline rows preserve the
caller's synchronization context. An async step resumes there unless its own code
opts out, for example with `ConfigureAwait(false)`. Later steps still start on the
caller's context. Timeout-enabled step bodies continue to run on the thread pool
so the timeout can bound synchronous work.

Do not replace `.BDTest()` with `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()`:
blocking can deadlock UI/STA or other single-threaded contexts. Keep the context
processing messages while awaiting. If a test relied on the old thread-pool mode,
schedule the required work explicitly. Use the fixture's `Context` to share state
between steps; step-local `AsyncLocal` mutations do not flow back to the caller.

This change does not include an analyzer or automatic code fix.
