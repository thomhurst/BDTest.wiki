Some frameworks might use specific exceptions to pass a test, and therefore we wouldn't want it to be marked as 'Failed' in our reports.

Use `BDTestSettings.SuccessExceptionTypes` to register types of exceptions that you wouldn't want to be marked as failures if thrown.

And `BDTestSettings.InconclusiveExceptionTypes` to register types of exceptions that mark a test inconclusive.

E.g.

```csharp
        [OneTimeSetUp]
        public void AllowAssertPassException()
        {
            if (!BDTestSettings.SuccessExceptionTypes.Contains(typeof(SuccessException)))
            {
                BDTestSettings.SuccessExceptionTypes.Add(typeof(SuccessException));
            }
        }
```

If using NUnitBDTestBase, the NUNit SuccessException from Assert.Pass 
And IgnoreException from Assert.Ignore() should automatically be registered.