The `[StoryText]` attribute is designed for outputting a human readable description of why we have created a group of tests. Who do they benefit and why are they needed?

Annotate your test classes with a `[StoryText]` attribute

```csharp
[Story(AsA = "Test User",
    IWant = "To Test",
    SoThat = "Things Work")]
public class MyTests : BDTestBase
{
    ...
}
```