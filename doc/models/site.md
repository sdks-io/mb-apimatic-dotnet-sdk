
# Site

## Structure

`Site`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AcceptsAmericanExpress` | `bool?` | Optional | When `true`, indicates that this site accepts American Express cards.<br /><br>When `false`, indicates that this site does not accept American Express credit cards. |
| `AcceptsDiscover` | `bool?` | Optional | When `true`, indicates that this site accepts Discover cards.<br /><br>When `false`, indicates that this site does not accept Discover credit cards. |
| `AcceptsMasterCard` | `bool?` | Optional | When `true`, indicates that this site accepts MasterCard cards.<br /><br>When `false`, indicates that this site does not accept MasterCard credit cards. |
| `AcceptsVisa` | `bool?` | Optional | When `true`, indicates that this site accepts Visa cards.<br /><br>When `false`, indicates that this site does not accept Visa credit cards. |
| `AllowsDashboardAccess` | `bool?` | Optional | When `true`, indicates that this site allows access to its dashboard.<br /><br>When `false`, indicates that this site does not allow access to its dashboard. |
| `ContactEmail` | `string` | Optional | The site’s email address. |
| `Description` | `string` | Optional | A description of the site. |
| `Id` | `int?` | Optional | The site ID. |
| `LogoUrl` | `string` | Optional | The URL to the site’s logo. |
| `Name` | `string` | Optional | The name of the site. |
| `PageColor1` | `string` | Optional | A hex code for a color the business owner uses in marketing. This color can be used to set a theme for an integration so that it matches the configured color-scheme for the business. |
| `PageColor2` | `string` | Optional | The hex code for a second color, to be used in the same manner as `pageColor1`. |
| `PageColor3` | `string` | Optional | The hex code for a third color, to be used in the same manner as `pageColor1`. |
| `PageColor4` | `string` | Optional | The hex code for a fourth color, to be used in the same manner as `pageColor1`. |
| `PricingLevel` | `string` | Optional | The MINDBODY pricing level for the business. Possible values are:<br>Accelerate - The business is on MINDBODY’s Accelerate pricing tier.<br>Grow - The business is on MINDBODY’s Essential pricing tier.<br>Legacy - The business is on an older MINDBODY pricing tier that is no longer offered.<br>Listing - The business is on an older MINDBODY pricing tier that is no longer offered.<br>Pro - The business is on an older MINDBODY pricing tier that is no longer offered.<br>Solo - The business is on an older MINDBODY pricing tier that is no longer offered.<br>Ultimate - The business is on MINDBODY’s Ultimate pricing tier. |
| `SmsPackageEnabled` | `bool?` | Optional | When `true`, indicates that the business uses SMS text messages to communicate with its clients.<br /><br>When `false`, indicates that the business does not use SMS text messages to communicate with its clients. |
| `TaxInclusivePrices` | `bool?` | Optional | When `true`, indicates that the total includes tax.<br /><br>When `false`, indicates that the total does not include tax. |
| `CurrencyIsoCode` | `string` | Optional | The currency ISO code for the site. |
| `CountryCode` | `string` | Optional | The country code for the site. |
| `TimeZone` | `string` | Optional | The time zone the site is located in. |
| `AcceptsDirectDebit` | `bool?` | Optional | When `true`, indicates that direct debit can be used by clients at this site.<br /><br>When `false`, indicates that direct debit can not by used by clients at this site. |
| `LeadChannels` | [`List<LeadChannel>`](../../doc/models/lead-channel.md) | Optional | The list of lead channels available for a subscriber/studio. |
| `PerStaffPricing` | `bool?` | Optional | When `true`, indicates that per-staff pricing is enabled at this site.<br /><br>When `false`, indicates that per-staff pricing is not enabled at this site. |

## Example (as JSON)

```json
{
  "AcceptsAmericanExpress": false,
  "AcceptsDiscover": false,
  "AcceptsMasterCard": false,
  "AcceptsVisa": false,
  "AllowsDashboardAccess": false,
  "ContactEmail": null,
  "Description": null,
  "Id": null,
  "LogoUrl": null,
  "Name": null,
  "PageColor1": null,
  "PageColor2": null,
  "PageColor3": null,
  "PageColor4": null,
  "PricingLevel": null,
  "SmsPackageEnabled": null,
  "TaxInclusivePrices": null,
  "CurrencyIsoCode": null,
  "CountryCode": null,
  "TimeZone": null,
  "AcceptsDirectDebit": null,
  "LeadChannels": [
    {
      "UniversalCustomerId": "00000000-0000-0000-0000-000000000000"
    }
  ],
  "PerStaffPricing": null
}
```

