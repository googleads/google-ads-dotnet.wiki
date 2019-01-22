# Introduction

Ads API Client library provides several configuration settings that you can use to customize the library behavior. You may configure the library beforehand using your application's `App.config / Web.config`, use your own [`IConfigurationRoot`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration?view=aspnetcore-2.0), or configure the library at run time. This page explores each of those options.

# List of settings

The following are the list of settings supported by the Google Ads .NET library.

## Connectivity settings
- **Timeout**: Use this key to set service timeout in milliseconds. Set this to -1 if you never want the service to timeout. See http://msdn.microsoft.com/en-us/library/system.net.httpwebrequest.timeout.aspx for details.
- **ProxyServer**: Set this to the HTTP proxy server URL if you are using a proxy to connect to the internet.
- **ProxyUser**: Set this to the username you require to authenticate against the proxy server. Leave this empty if a username is not required.
- **ProxyPassword**: Set this to the password of `ProxyUser` if you set a value for `ProxyUser`.
- **ProxyDomain**: Set this to the domain for `ProxyUser` if your proxy server requires one to be set.

## OAuth2 settings

When using OAuth2 to authenticate your calls against the Google Ads API servers, you should set the following configuration keys:

- **AuthorizationMethod**: This should be set to OAuth2.
- **OAuth2Mode**: This should be set to `APPLICATION` or `SERVICE_ACCOUNT`
- **OAuth2ClientId**: Set this value to your OAuth2 client id.
- **OAuth2ClientSecret**: Set this value to your OAuth2 client secret.
- **OAuth2Scope**: Set this value to different scopes if you want to authorize OAuth2 tokens for multiple APIs. This setting is optional.

If you are using `OAuth2Mode == APPLICATION`, then you need to set the following additional configuration keys.

- **OAuth2RefreshToken**: Set this value to a pre-generated OAuth2 refresh token if you wish to reuse OAuth2 tokens. This setting is optional.
- **OAuth2RedirectUri**: Set this value to the OAuth2 redirect url. This setting is optional.

See the following guides for more details:
- [API access on behalf of your clients (webflow)](https://github.com/googleads/googleads-dotnet-lib/wiki/API-access-on-behalf-of-your-clients-(web-flow))
- [API access using own credentials (installed application flow)](https://github.com/googleads/google-ads-dotnet/wiki/API-access-using-own-credentials-(installed-application-flow))

If you are using `OAuth2Mode == SERVICE_ACCOUNT`, then you need to set the following additional configuration keys.

- **OAuth2PrnEmail**: Set this value to the login email of the account you are impersonating.
- **OAuth2SecretsJsonPath**: Set this value to the OAuth2 JSON configuration file path.

See the following guide for more details:
- [API access using own credentials (server-to-server flow)](https://github.com/googleads/google-ads-dotnet/wiki/API-access-using-own-credentials-(server-to-server-flow))

## Google Ads API settings

The following settings are specific to the Google Ads API.

- **DeveloperToken**: Set this to your developer token.

# Configuring using App.config

All the settings specific to `Google Ads API` are stored in the `GoogleAdsApi` node of the `App.config` file. This node has a similar structure to the [`AdWordsApi` node](https://github.com/googleads/googleads-dotnet-lib/wiki/Understanding-App.config) that's used by the [AdWords API .NET library](https://github.com/googleads/googleads-dotnet-lib), for ease of use and interop with that library. A typical configuration `App.config` might like follows:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="GoogleAdsApi" type="System.Configuration.DictionarySectionHandler" />
  </configSections>
  <GoogleAdsApi>
    <!-- Set the service timeout in milliseconds. -->
    <add key="Timeout" value="2000" />
    
    <!-- Proxy settings for library. -->
    <add key="ProxyServer" value="http://localhost:8888"/>
    <add key="ProxyUser" value=""/>
    <add key="ProxyPassword" value=""/>
    <add key="ProxyDomain" value=""/>
    
    <!-- API-specific settings -->
    <add key="DeveloperToken" value="******"/>

    <!-- OAuth2 settings -->  
    <add key="OAuth2Mode" value="APPLICATION"/>
    <add key = 'OAuth2ClientId' value = '******.apps.googleusercontent.com' />
    <add key = 'OAuth2ClientSecret' value = '******' />
    <add key = 'OAuth2RefreshToken' value = '******' />
  </GoogleAdsApi>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5.2" />
  </startup>
</configuration>
```

## Specifying a separate App.config file

If you don't want to get your `App.config` cluttered, you could move the library-specific configuration into its own configuration file using the [configSource](http://msdn.microsoft.com/en-us/library/system.configuration.sectioninformation.configsource.aspx) property. 

### Step 1: Specify a configSource in your App.config

Modify your `App.config` to look like this:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="GoogleAdsApi" type="System.Configuration.DictionarySectionHandler"/>
  </configSections>
  <GoogleAdsApi configSource="GoogleAdsApi.config"/>
…
</configuration>
```

### Step 2: Specify the contents of your config file

Now create another config file with the name you specified on `configSource`, and move the configuration node from your `App.config` into this file, as follows:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<GoogleAdsApi>
  … More settings 
</GoogleAdsApi>
```

### Step 3: Fix the build rules in your csproj

Finally, include new configuration file in your project. Change the properties of this file to **Always copy to output folder**.

Now build and run your project. Your application will start picking up values from the new configuration file.

# Configuring using a custom JSON file

You may use an [`IConfigurationRoot`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot?view=aspnetcore-2.0) instance to configure the client library. A typical example using JSON would look like follows:

## Create a JSON file

Create a JSON file named `GoogleAdsApi.json` that has similar structure as the App.config file.

```js
{
  "Timeout": "2000",
  
  "ProxyServer": "http://localhost:8888",
  "ProxyUser": "",
  "ProxyPassword": "",
  "ProxyDomain": "",

  "DeveloperToken": "******",

  "OAuth2Mode": "APPLICATION",
  "OAuth2ClientId": "******.apps.googleusercontent.com",
  "OAuth2ClientSecret": "******",
  "OAuth2RefreshToken": "******",
}
```

## Load the configuration

Next, load the json file into an `IConfigurationRoot`.

```C#
ConfigurationBuilder builder = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("GoogleAdsApi.json");
IConfigurationRoot configRoot = builder.Build();

GoogleAdsConfig config = new GoogleAdsConfig(configRoot);
GoogleAdsClient client = new GoogleAdsClient(config);
```

# Configuring using settings.json

The process here is similar to using a custom JSON, except that the keys should be in a section named "GoogleAdsApi", like this:

```js
{
  "GoogleAdsApi": {
    "DeveloperToken": "******",
    "OAuth2Mode": "APPLICATION",
    "OAuth2ClientId": "******.apps.googleusercontent.com",
    "OAuth2ClientSecret": "******",
    "OAuth2RefreshToken": "******",
    ...
  }
  // More settings...
}
```

Next, you can use the `IConfiguration` instance in your page as follows:

```c#
IConfigurationSection section = Configuration.GetSection("GoogleAdsApi");
GoogleAdsConfig config = new GoogleAdsConfig(section);
GoogleAdsClient client = new GoogleAdsClient(config);
```

# Configuring the library at runtime.

You may also initialize the `GoogleAdsClient` at runtime, as shown below:

## Example 1: Initialize the configuration at runtime.

```c#
GoogleAdsConfig config = new GoogleAdsConfig() {
  DeveloperToken = "******",
  OAuth2Mode = "APPLICATION",
  OAuth2ClientId = "******.apps.googleusercontent.com",
  OAuth2ClientSecret = "******",
  OAuth2RefreshToken = "******"
};

GoogleAdsClient client = new GoogleAdsClient(config);
```

## Example 2: Load from App.config, but override a setting.

```c#
GoogleAdsClient client = new GoogleAdsClient(config);
client.Config.DeveloperToken = "******";
```
