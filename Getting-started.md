# Introduction

This guide gives a brief overview of how to get started with the Google Ads API .NET library.

# Create a GoogleAdsClient instance

The most important classes in the Google Ads API .NET library is the GoogleAdsClient class. It allows you to create a pre-configured service class that can be used for making API calls. GoogleAdsClient provides a default constructor that creates a user object using the settings specified in your application’s `App.config / Web.config`. Refer to [this wiki article](/googleads/google-ads-dotnet/wiki/Configuring-the-client-library) for details on various settings supported in the client library and configuration options.

```C#
// Create a new GoogleAdsClient with the App.config settings.
GoogleAdsClient user = new GoogleAdsClient();
```

# Create a service

GoogleAdsClient provides a `GetService` method that can be used to create an Ads service.

```C#
CampaignServiceClient campaignService = client.GetService(Services.v0.CampaignService);
// Now make calls to CampaignService.
```

We provide a `Services` class that enumerates all the supported API versions and services. The `GetService` method accepts these enumeration objects as argument when creating the service. For example, to create an instance of `CampaignServiceClient` for version `v0` of Google Ads API, you need to call `GoogleAdsClient.GetService` method with `Services.v0.CampaignService` as the argument, as shown above.

# Authenticating your API calls

Google Ads API uses OAuth2 as authentication mechanism. Refer to one of the following wiki articles depending on your use case.
- [API access on behalf of your clients (web-flow)](/googleads/google-ads-dotnet/wiki/API-access-on-behalf-of-your-clients-(web-flow))
- [API access using own credentials (installed-application-flow)](/googleads/google-ads-dotnet/wiki/API-access-using-own-credentials-(installed-application-flow))
- [API access using own credentials (server-to-server-flow)](/googleads/google-ads-dotnet/wiki/API-access-using-own-credentials-(server-to-server-flow))

# Configuring the Ads user instance at runtime.

See [the wiki guide on configuration](/googleads/google-ads-dotnet/wiki/Configuring-the-client-library) for examples and instructions.

# Thread safety

It is not safe to share a `GoogleAdsClient` instance between multiple threads, since the configuration changes you make on an instance in one thread might affect the services you create on other threads. Operations like obtaining new service instances from a `GoogleAdsClient` instance, making calls to multiple services in parallel, etc., are thread-safe.

A multithreaded application would look something like this:

```C#
GoogleAdsClient client1 = new GoogleAdsClient();
GoogleAdsClient client2 = new AdWordsUser();

Thread userThread1 = new Thread(addAdGroups);
Thread userThread2 = new Thread(addAdGroups);

userThread1.start(user1);
userThread2.start(user2);

userThread1.join();
userThread2.join();

public void addAdGroups(object data) {
  GoogleAdsClient client = (GoogleAdsClient) data;
  // Do more operations here.
  ...
}
```

# Handling errors
Not all API calls will succeed, the server can throw errors if your API calls will fail for some reason. It is important to capture API errors and handle them appropriately.

A `GoogleAdsException` instance is thrown when an API error occurs. It has details that help you figure out what went wrong. A minimal example is given below:

```c#
// Get the CampaignService.
CampaignServiceClient campaignService = client.GetService(Services.V0.CampaignService);

// Create a campaign for update.
Campaign campaignToUpdate = new Campaign() {
  ResourceName = ResourceNames.Campaign(customerId, campaignId),
  // More fields to update.
  // ...
};

// Create the operation.
CampaignOperation operation = new CampaignOperation() {
  Update = campaignToUpdate,
  UpdateMask = FieldMasks.AllSetFieldsOf(campaignToUpdate)
};

try {
  // Update the campaign.
  MutateCampaignsResponse response = campaignService.MutateCampaigns(
      customerId.ToString(), new CampaignOperation[] { operation });

  // Display the results.
  // ...
} catch (GoogleAdsException e) {
  Console.WriteLine("Failure:");
  Console.WriteLine($"Message: {e.Message}");

  // Can examine to get more error details.
  Console.WriteLine($"Failure: {e.Failure}");

  // Can be shared with Google for further troubleshooting.
  Console.WriteLine($"Request ID: {e.RequestId}");
}
```
