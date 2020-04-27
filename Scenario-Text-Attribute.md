The `[ScenarioText]` attribute is designed for outputting a human readable description of what a test is doing.

Annotate your tests with a `[ScenarioText]` attribute and write a description of that test.

```csharp
[Test]
[ScenarioText("Test that doing ### returns ###")]
public void Test1()
{
    Given(() => Action1())
        .When(() => Action2())
        .Then(() => Assertion1())
        .And(() => Assertion2())
        .BDTest();
}
```