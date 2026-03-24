# Pricing Option

```csharp
PricingOptionController pricingOptionController = client.PricingOptionController;
```

## Class Name

`PricingOptionController`


# Update Pricing Option

Update Pricing Option data such as name, details, price, discontinued using PricingOptionId(product id)

```csharp
UpdatePricingOptionAsync(
    string version,
    Models.UpdatePricingOptionRequest request,
    string siteId,
    string authorization = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `version` | `string` | Template, Required | version of the api. |
| `request` | [`UpdatePricingOptionRequest`](../../doc/models/update-pricing-option-request.md) | Body, Required | - |
| `siteId` | `string` | Header, Required | ID of the site from which to pull data. |
| `authorization` | `string` | Header, Optional | A staff user authorization token. |

## Response Type

`Task<object>`

## Example Usage

```csharp
string version = "6";
UpdatePricingOptionRequest request = new UpdatePricingOptionRequest
{
    ProductId = 16.72,
    Name = "Name6",
    Price = 195.96,
    OnlinePrice = 230.48,
    Count = 242,
    SellOnline = false,
};

string siteId = "-99";
string authorization = "authorization6";
try
{
    object result = await pricingOptionController.UpdatePricingOptionAsync(
        version,
        request,
        siteId,
        authorization
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

