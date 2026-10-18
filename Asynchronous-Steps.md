BDTest supports asynchronous operations. In any Given, When, Then or And, you can pass in an asynchronous or a non-asynchronous call.

Await `.BDTestAsync()` or directly await the builder, and make the test return
`Task` instead of `void`. Step methods may still be synchronous.

The next major release removes the blocking `.BDTest()` API. These asynchronous
patterns also work with current releases. See [Migrating to async-only execution](Migrating-to-async-only-execution).

```csharp
public class MyTests : BDTestBase
{
    [Test]
    public async Task Test1() {
       await Given(() => Action1Async())
             .When(() => Action2Async())
             .Then(() => Action3Async())
             .BDTestAsync();
    }
}
```

Direct await works for both scenario chains and scenario outlines:

```csharp
[Test]
public async Task Test1() => await Given(() => Action1Async())
    .When(() => Action2Async()).Then(() => Action3Async());
```

In the next major release, steps, hooks, retries, and outline rows preserve the
caller's synchronization context. A step can opt out within its own code using
`ConfigureAwait(false)`; later steps still start on the caller's context. Configured
timeouts explicitly run step bodies on the thread pool to bound synchronous work.
Never block a single-threaded context with `.Result`, `.Wait()`, or
`.GetAwaiter().GetResult()`. Keep the context processing messages while awaiting.
