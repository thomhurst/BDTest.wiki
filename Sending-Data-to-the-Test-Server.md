> Examples below use asynchronous execution, supported by current releases and required by the next major release. See [the migration guide](Migrating-to-async-only-execution).

Note: Only tests run via the BDTest syntax will be sent to the test report server.
```csharp
await Given(...)
.When(...)
.Then(...)
.BDTestAsync();
```

At the end of all of your tests being run, you need to call the static method `BDTestReportServer.SendDataAndGetReportUriAsync(Uri, BDTestRunDescriptor)`

That's it!

In NUnit, that involves just having a class in your test assembly that looks like this:

```csharp
    [SetUpFixture]
    public class GlobalTestTearDown
    {
        [OneTimeTearDown]
        public async Task SendBDTestReportServerData()
        {
            var reportUri = await BDTestReportServer.SendDataAndGetReportUriAsync(
                        new Uri("https://myexamplebdtestserver.com"),
                        new BDTestRunDescriptor
                        {
                            Tag = "API Acceptance Tests",
                            BranchName = GetCurrentBranchName(), // Can get your build server to pass this in as an EnvironmentVariable;
                            Environment = "Pre-Production"
                        });

            Console.WriteLine($"BDTest Report Server Results: {reportUri}");
        }
    }
```

After your tests have finished, simply navigate to your test report server, and your latest test results will show on the homepage.