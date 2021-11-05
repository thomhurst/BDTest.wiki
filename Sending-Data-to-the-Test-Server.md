At the end of all of your tests being run, you need to call the static method `BDTestReportServer.SendDataAndGetReportUriAsync(Uri)`

That's it!

In NUnit, that involves just having a class in your test assembly that looks like this:

```csharp
    [SetUpFixture]
    public class GlobalTestTearDown
    {
        [OneTimeTearDown]
        public async Task SendBDTestReportServerData()
        {
            var uri = await BDTestReportServer.SendDataAndGetReportUriAsync(
                new Uri("https://asos-cus-prof-bdtest-report-server.azurewebsites.net"));

            Console.WriteLine($"BDTest Report Server Results: {uri}");
        }
    }
```

After your tests have finished, simply navigate to your test report server, and your latest test results will show on the homepage.