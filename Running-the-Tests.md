These tests use the [TestEasy](https://github.com/Microsoft/TestEasy) UI framework for doing automated UI testing on the WebJobs SDK Dashboard. The tests are designed to run a test app using the latest WebJobs SDK to generate output, and verify that the Dashboard produces the expected output. The tests will open the browser and click around in the Dashboard UI and perform verifications. The goal of the tests is to verify that the Dashboard package under test doesn't have any regressions.

### Setup
To run the tests locally, you must do the following setup:

* Set the following app settings or environment variables
  * **DashboardSiteExtensionLocation** - point this to to the full file path to the **unzipped** Dashboard site extension. You can get this from the WebJobs SDK build.
  * **StorageAccount** - set this to the Azure Storage account you want to use for the tests
  * **ServiceBusAccount** - set this to the ServiceBus account you want to use for the tests
  * **TestBrowser** - set this to **IE**. It is recommended that you use IE for the tests
  * **TestEasySupportPath** - set this to the full path to the TestEasy support files. Details on how to get these support files can be found in the [TestEasy](https://github.com/Microsoft/TestEasy) documentation. At a minimum, you'll need the `default.config` and `IEDriverServer.exe' files.
* Make sure your **AzureWebJobsStorage** and **AzureWebJobsDashboard** settings are empty

Once the above is set up, you can run the tests in VS using xUnit. Being UI tests, they can sometimes be flaky. From time to time you'll get a few failures, that will succeed on rerun.

