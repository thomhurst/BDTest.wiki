> Examples below use asynchronous execution, supported by current releases and required by the next major release. See [the migration guide](Migrating-to-async-only-execution).

Tests can be constructed either by extending from a base class (recommended for cleaner and more readable tests), or by using the test builder object.

Extending from `BDTestBase`

```csharp
public class MyTests : BDTestBase
{
    [Test]
    public async Task Test1() {
        await Given(() => Action1())
        .When(() => Action2())
        .Then(() => Action3())
        .BDTestAsync();
    }
}
```

Or by using the `BDTestBuilder` object

```csharp
public class MyTests 
{
    [Test]
    public async Task Test1() {
        await new BDTestBuilder().Given(() => Action1())
                            .When(() => Action2())
                            .Then(() => Action3())
                            .BDTestAsync();
    }
}
```

## Best Practice

BDTest enforces best practice: 
- Tests MUST contain 
	- `Given` + `When` + `Then` and executed with direct `await` or an awaited `BDTestAsync()`
	- OR
	- `When` + `Then` and executed with direct `await` or an awaited `BDTestAsync()`
	
	The former would be when a test needs setup to get to the required state. The latter if no state is required.
	
- Tests MUST start with a `Given` or a `When`
	- Off of a `Given` you can have `And` or `When`
	  - Off of an `And` you can  have `And` or `When`
	- Off of a `When` you can have a `Then` 
	  - (No `And` - We should be testing one action!)
	- Off of a `Then` you can have `And` or `await` or `BDTestAsync()`
	  - Off of an `And` you can  have `And` or `await` or `BDTestAsync()`