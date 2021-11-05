This requires that you have `BDTest.ReportGenerator` installed.

You will need to create a global tear down method that runs after all of your tests, and in that method you need to call
`BDTestReportGenerator.Generate();`

Example in NUnit would be a class like this:

```csharp
    [SetUpFixture]
    public class TestSetup
    {
        [OneTimeTearDown]
        public void GlobalTeardown()
        {
            BDTestReportGenerator.Generate();
        }
    }
```

This will generate you reports in your output directory.