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

For me, I created an `AzureStorageDataStore` (See the bottom of this post for the implementation.)
Once you have your implementation, you need to register it in the ASP.NET Dependency Injection framework, registering it under the DataStore property of the options when calling `AddBdTestReportControllersAndViews`:
```csharp
            services
                .AddControllersWithViews()
                .AddBdTestReportControllersAndViews(options =>
                {
                    options.DataStore = new AzureStorageDataStore();
                });
```

That's it! You should have a report server with a persistent data store now.