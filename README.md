
# Getting Started with MINDBODY Public API

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package MbApimaticSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/MbApimaticSDK/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| CustomHeaderAuthenticationCredentials | [`CustomHeaderAuthenticationCredentials`](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using MINDBODYPublicAPI.Standard;
using MINDBODYPublicAPI.Standard.Authentication;

namespace ConsoleApp;

MINDBODYPublicAPIClient client = new MINDBODYPublicAPIClient.Builder()
    .CustomHeaderAuthenticationCredentials(
        new CustomHeaderAuthenticationModel.Builder(
            "API-Key"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Build();
```

### Configuration-Based Initialization

```csharp
using MINDBODYPublicAPI.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = MINDBODYPublicAPIClient
    .FromConfiguration(configuration.GetSection("MINDBODYPublicAPI"));
```

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md) section for details.

## Authorization

This API uses the following authentication schemes.

* [`API-Key (Custom Header Signature)`](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)

## List of APIs

* [Appointment](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/appointment.md)
* [Class](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/class.md)
* [Client](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/client.md)
* [Cross Site](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/cross-site.md)
* [Enrollment](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/enrollment.md)
* [Payroll](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/payroll.md)
* [Pick a Spot](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/pick-a-spot.md)
* [Pricing Option](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/pricing-option.md)
* [Sale](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/sale.md)
* [Site](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/site.md)
* [Staff](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/staff.md)
* [User Token](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/controllers/user-token.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/sdks-io/mb-apimatic-dotnet-sdk/tree/1.0.0/doc/unix-date-time-converter.md)

