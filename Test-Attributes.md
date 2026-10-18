> Examples below use asynchronous execution, supported by current releases and required by the next major release. See [the migration guide](Migrating-to-async-only-execution).

These attributes will be used for constructing your reports and producing human readable output.

#### StoryText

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

#### Scenario Text

Annotate your tests with a `[ScenarioText]` attribute

```csharp
[Test]
[ScenarioText("Custom Scenario")]
public async Task Test1()
{
    await Given(() => Action1())
        .When(() => Action2())
        .Then(() => Action3())
        .And(() => Action4())
        .BDTestAsync();
}
```

#### Step Text

Annotate your steps/methods with a `[StepText]` attribute

```csharp
[StepText("I perform my second action")]
public void Action2()
{
    ...
}
```

#### Step Text (with parameters)

Use parameter indexes to substitute in your arguments to the steptext

```csharp
[StepText("my name is {0} {1}")]
public void SetName(string firstName, string lastName)
{
    ...
}

public async Task TestSetName() 
{
    await Given(() => SetName("Tom", "Longhurst")) // StepText should equal "Given my name is Tom Longhurst"
    .When(() => SetName("Tom", "Longhurst")) // StepText should equal "When my name is Tom Longhurst"
    .Then(() => SetName("Tom", "Longhurst")) // StepText should equal "Then my name is Tom Longhurst"
    .And(() => SetName("Tom", "Longhurst")); // StepText should equal "And my name is Tom Longhurst"
}
```

#### Overriding Step Text

Sometimes, you can't generate a nice step text from attributes due to compile-time constant restraints,
or you might have a method that takes a Func<> and won't implicitly convert to a nice readable string.

The way around this would be to add a `.WithStepText(() => "text")` call to your step.

For instance, I have a method which takes a Func, and it's used to update fields on an API Request Model. I did this so that I don't have to create lots of different methods doing a similar thing. The trade off here was that I can't have a StepText that specifically outlined what I was doing for each test.

So I can override this to a different value for each test, and provide a better context to what action I am performing.
This looks like:

```csharp
.When(() => MyUpdateSteps.UpdateTheField(request => nameof(request.EmailAddress), newEmailAddress)).WithStepText(() => $"I call update customer with a new email address of '{newEmailAddress}'")
```