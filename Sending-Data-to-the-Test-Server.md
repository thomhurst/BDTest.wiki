Note: Only tests run via the BDTest syntax will be sent to the test report server.
```csharp
Given(...)
.When(...)
.Then(...)
.BDTest();
```

At the end of all of your tests being run, you need to call the static method `BDTestReportServer.SendDataAndGetReportUriAsync(Uri)`

There is also a static class `BDTestSettings` with some static properties that it is recommended you populate, as these will be sent with your test results to help you distinguish test results.

That's it!

In NUnit, that involves just having a class in your test assembly that looks like this:

```csharp
    [SetUpFixture]
    public class GlobalTestTearDown
    {
        [OneTimeTearDown]
        public async Task SendBDTestReportServerData()
        {
            BDTestSettings.Tag = "API Acceptance Tests";
            BDTestSettings.Branch = GetCurrentBranchName(); //Can get your build server to pass this in as an EnvironmentVariable;
            BDTestSettings.Environment = "Pre-Production";

            var uri = await BDTestReportServer.SendDataAndGetReportUriAsync(
                new Uri("https://www.myexamplebdtestserver.com"));

            Console.WriteLine($"BDTest Report Server Results: {uri}");
        }
    }
```

After your tests have finished, simply navigate to your test report server, and your latest test results will show on the homepage.