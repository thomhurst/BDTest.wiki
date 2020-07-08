I've written a BDTest Report Server as a way to persist test results, easily compare, easily find, and easily share with others with just a URL instead of zipping up report files!

The setup is a bit more involved, but it's not too difficult, trust me :)

## Creating the ASP.NET Core Web App

Firstly, create a .NET Core 3.1 Web App. Visual Studio should be able to create you one from a template. 

Visual Studio > New Project > ASP.NET Core Web Application (C#)

Remove any unwanted controllers/views created by the template.

Install the NuGet package `BDTest.NetCore.Razor.ReportMiddleware`

In your startup class call:

```csharp
            services
                .AddRazorPages()
                .AddBdTestReportControllersAndViews();
```

That's it! Boot up your server! You should be able to navigate to the endpoint `/bdtest/report/test-runs` and see a UI with an empty test list.
Right now we've set up no backing store, so everything sent to your report server is in memory. So if your server gets rebooted, then you'll lose your test data.

## Persistent Data

If you want to persist your data somewhere, you need to create a class that implements the `IBDTestDataStore` interface. 

You can choose anywhere you like for this. 
For me, I chose Azure CosmosDB, which is a NoSQL database in Azure. It has a free tier, which is perfect for this, as the BDTest Server won't hammer the database, it just queries it every now and again, so has consumes very little resources.

&nbsp;

For the `IBDTestDataStore` interface, you will have 4 methods to implement:

```csharp
Task StoreTestData(string id, BDTestOutputModel data);
```
- This is to store the data for a test result, and it should be stored using the given ID.


```csharp
Task<BDTestOutputModel> GetTestData(string id);
```
- This is to retrieve the test result data with the given ID.


```csharp
Task StoreTestRunRecord(TestRunSummary testRunSummary);
```
- This is to store a 'summary' of a test run. This is used to populate the Test Runs list.


```csharp
Task<TestRunSummary[]> GetAllTestRunRecords();
```
- This is to get all of the test run summaries to display on the Test Runs list.

&nbsp;
&nbsp;

For me, I created a `CosmosBDTestDataStore` (See the bottom of this post for the implementation.)
Once you have your implementation, you need to register it in the ASP.NET Dependency Injection framework, registering it under the IBDTestDataStore interface like so:
```csharp
services.AddSingleton<IBDTestDataStore>(new CosmosBDTestDataStore("AccountEndpoint=https://localhost:8081/;AccountKey=C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw==;"));
```

That's it! You should have a report server with a persistent data store now.

## Hosting it

And now you need to host it somewhere. Azure has a free tier for App Services, so if you have an Azure account, create a new `App Service`, and register it using the free tier. (You can up this later if you need)
Then in Visual Studio, you can right-click your ASP.NET Web App and click `Publish` - If you log into your Azure account, Visual Studio should be able to find your new App Service and publish straight to it.

## Protecting it

This is used by me and my team and work, and we didn't want a public-facing server that could expose the inner workings of our system in the test output.
We didn't really see the URL getting out into the wider world, but best to be safe rather than sorry.
Fortunately, with the wonder that is ASP.NET Core, we can register Authorization middlewares to protect the server from unintended use.

We registered an Azure AD middleware, and thus only company employees in our active directory could view it, and it worked absolutely perfectly. If you weren't authenticated, you were challenged with the azure AD login screen.

If you implement something like this, it's a nice little touch to have a "Hi, name!" message on your page.
You can do this by creating a class that implements `IBDTestCustomHeaderLinksProvider` and registering it in the dependency injection, just like the data store. I'll provide an example of this also at the bottom of this post.

## Implementation Examples

### CosmosBDTestDataStore Implementation

```csharp
    public class CosmosBDTestDataStore : IBDTestDataStore
    {
        private const string RecordDateTimeModelsKey = "RecordDateTimeModels";

        private readonly Container _testRecordContainer;
        private readonly Container _testRunSummaryContainer;

        public CosmosBDTestDataStore(string connectionString)
        {
            var cosmosClient = new CosmosClient(connectionString);
            
            _testRecordContainer = cosmosClient
                .CreateDatabaseIfNotExistsAsync("bdtest-reports")
                .GetAwaiter().GetResult()
                .Database
                .CreateContainerIfNotExistsAsync(new ContainerProperties("test-data", "/id"))
                .GetAwaiter().GetResult();
            
            _testRunSummaryContainer = cosmosClient
                .CreateDatabaseIfNotExistsAsync("bdtest-reports")
                .GetAwaiter().GetResult()
                .Database
                .CreateContainerIfNotExistsAsync(new ContainerProperties("test-run-summary", "/id"))
                .GetAwaiter().GetResult();
        }

        public async Task<BDTestOutputModel> GetTestData(string id)
        {
            try
            {
                var item = await _testRecordContainer.ReadItemAsync<BDTestOutputModel>(id, new PartitionKey(id));
                return item.Resource;
            }
            catch (CosmosException e) when (e.StatusCode == HttpStatusCode.NotFound)
            {
                return null;
            }
        }

        public async Task StoreTestData(string id, BDTestOutputModel data)
        {
            await _testRecordContainer.CreateItemAsync(data, new PartitionKey(id));
        }

        public async Task StoreTestRunRecord(TestRunSummary testRunSummary)
        {
            var records = new List<TestRunSummary>();

            try
            {
                var result = await _testRunSummaryContainer.ReadItemAsync<CosmosRecordModel>(RecordDateTimeModelsKey,
                    new PartitionKey(RecordDateTimeModelsKey));

                records.AddRange(result.Resource.RecordDateTimeModels);
            }
            catch (CosmosException e) when (e.StatusCode == HttpStatusCode.NotFound)
            {
                // Ignored - Just means our collection that we initialised is still empty!
            }

            records.Add(testRunSummary);

            // Only keep the last 100 records
            var recordsToSave = records
                .OrderByDescending(record => record.StartedAtDateTime)
                .Take(100)
                .ToList();

            try
            {
                await _testRunSummaryContainer.ReplaceItemAsync(new CosmosRecordModel
                    {
                        RecordDateTimeModels = recordsToSave
                    }, RecordDateTimeModelsKey,
                    new PartitionKey(RecordDateTimeModelsKey));
            }
            catch (CosmosException e) when (e.StatusCode == HttpStatusCode.NotFound)
            {
                await _testRunSummaryContainer.CreateItemAsync(new CosmosRecordModel
                    {
                        RecordDateTimeModels = recordsToSave
                    },
                    new PartitionKey(RecordDateTimeModelsKey));
            }

            // Delete purged records
            await Task.WhenAll(
                records.Except(recordsToSave)
                    .Select(record =>
                        _testRecordContainer.DeleteItemAsync<dynamic>(record.RecordId,
                            new PartitionKey(record.RecordId))));
        }

        public async Task<TestRunSummary[]> GetAllTestRunRecords()
        {
            var records = new List<TestRunSummary>();

            try
            {
                var result = await _testRunSummaryContainer.ReadItemAsync<CosmosRecordModel>(RecordDateTimeModelsKey,
                    new PartitionKey(RecordDateTimeModelsKey));
                
                records.AddRange(result.Resource.RecordDateTimeModels);
            }
            catch (CosmosException e) when(e.StatusCode == HttpStatusCode.NotFound)
            {
                // Ignored - Just means our collection that we initialised is still empty!
            }

            return records.OrderByDescending(record => record.StartedAtDateTime).ToArray();
        }
    }

    public class CosmosRecordModel
    {
        [JsonProperty("id")]
        public string Id { get; } = "RecordDateTimeModels";
        public List<TestRunSummary> RecordDateTimeModels { get; set; }
    }
```

### IBDTestCustomHeaderLinksProvider class
```csharp
    public class CustomHeaderLinks : IBDTestCustomHeaderLinksProvider
    {
        private readonly IHttpContextAccessor _httpContextAccessor;

        public CustomHeaderLinks(IHttpContextAccessor httpContextAccessor)
        {
            _httpContextAccessor = httpContextAccessor;
        }
        
        public List<CustomLinkData> GetCustomLinks()
        {
            var name = _httpContextAccessor.HttpContext.User.FindFirst("name").Value;
            return new List<CustomLinkData>
            {
                new CustomLinkData($"Hi, {name}!", null)
            };
        }
    }
```