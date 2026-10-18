# Using xUnit v3 in the next major BDTest release

`BDTest.xUnit` now requires xUnit v3. This is a breaking change in the next major
BDTest release; existing xUnit v2 projects must migrate before upgrading.
The adapter remains signed and targets `netstandard2.0`.

Replace the `xunit` 2.x package with `xunit.v3.mtp-off` (currently `4.0.2`) to keep
using VSTest, and set `<OutputType>Exe</OutputType>` in the test project. Keep
`Microsoft.NET.Test.Sdk` and `xunit.runner.visualstudio` (4.x). The repository uses
this setup with `dotnet test`, so no pipeline runner change is required. Projects
that choose Microsoft.Testing.Platform instead can use `xunit.v3` and follow
[xUnit's runner configuration](https://xunit.net/docs/getting-started/v3/microsoft-testing-platform).
The version number `4.0.2` belongs to the xUnit v3 framework package family.

Inherit from `XUnitBDTestBase<TContext>` without a constructor argument:

```csharp
using BDTest.Test;
using BDTest.xUnit;
using Xunit;

public class CheckoutTests : XUnitBDTestBase<CheckoutContext>
{
    [Fact]
    public async Task CompletesCheckout()
    {
        await Given(() => Context.AddItem())
            .When(() => Context.Checkout())
            .Then(() => Assert.True(Context.IsComplete))
            .BDTestAsync();
    }
}
```

Remove constructors that only passed `ITestOutputHelper` to `base(...)`. If the
helper is still needed for output, use `Xunit.ITestOutputHelper` instead of
`Xunit.Abstractions.ITestOutputHelper` and keep it in your derived class only.
Execution IDs come from the public `TestContext.Current.Test.UniqueID`, so theory
rows have separate IDs and contexts even when their data is not serializable.
Runtime BDTest skip rules now produce skipped xUnit results instead of throwing
`NotSupportedException`.
