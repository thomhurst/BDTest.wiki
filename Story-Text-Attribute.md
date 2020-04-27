The `[StoryText]` attribute is designed for outputting a human readable description of why we have created a group of tests. Who do they benefit and why are they needed?

Annotate your test classes with a `[StoryText]` attribute

```csharp
[Story(AsA = "test User",
    IWant = "to Test",
    SoThat = "things Work")]
public class MyTests : BDTestBase
{
    ...
}
```

There is also the property `AsAn` for if `AsA` doesn't read well.

```csharp
[Story(AsAn = "authenticated customer",
    IWant = "to access my account",
    SoThat = "I can check my details")]
public class MyTests : BDTestBase
{
    ...
}
```