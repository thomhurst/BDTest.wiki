> Examples below use asynchronous execution, supported by current releases and required by the next major release. See [the migration guide](Migrating-to-async-only-execution).

The `[ScenarioText]` attribute is designed for outputting a human readable description of what a test is doing.

Annotate your tests with a `[ScenarioText]` attribute and write a description of that test.

```csharp
[Test]
[ScenarioText("Test that doing ### returns ###")]
public async Task Test1()
{
    await Given(() => Action1())
        .When(() => Action2())
        .Then(() => Assertion1())
        .And(() => Assertion2())
        .BDTestAsync();
}
```