
# Location

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AdditionalImageURLs` | `List<string>` | Optional | A list of URLs of any images associated with this location. |
| `Address` | `string` | Optional | The first line of the location’s street address. |
| `Address2` | `string` | Optional | A second address line for the location’s street address, if needed. |
| `Amenities` | [`List<Amenity>`](../../doc/models/amenity.md) | Optional | A list of strings representing amenities available at the location. |
| `BusinessDescription` | `string` | Optional | The business description for the location, as configured by the business owner. |
| `City` | `string` | Optional | The location’s city. |
| `Description` | `string` | Optional | A description of the location. |
| `HasClasses` | `bool?` | Optional | When `true`, indicates that classes are held at this location.<br /><br>When `false`, Indicates that classes are not held at this location. |
| `Id` | `int?` | Optional | The ID assigned to this location. |
| `Latitude` | `double?` | Optional | The location’s latitude. |
| `Longitude` | `double?` | Optional | The location’s longitude. |
| `Name` | `string` | Optional | The name of this location. |
| `Phone` | `string` | Optional | The location’s phone number. |
| `PhoneExtension` | `string` | Optional | The location’s phone extension. |
| `PostalCode` | `string` | Optional | The location’s postal code. |
| `SiteID` | `int?` | Optional | The ID number assigned to this location. |
| `StateProvCode` | `string` | Optional | The location’s state or province code. |
| `Tax1` | `double?` | Optional | A decimal representation of the location’s first tax rate. Tax properties are provided to apply all taxes to the purchase price that the purchase is subject to. Use as many tax properties as needed to represent all the taxes that apply in the location. Enter a decimal number that represents the appropriate tax rate. For example, for an 8% sales tax, enter 0.08. |
| `Tax2` | `double?` | Optional | A decimal representation of the location’s second tax rate. See the example in the description of Tax1. |
| `Tax3` | `double?` | Optional | A decimal representation of the location’s third tax rate. See the example in the description of Tax1. |
| `Tax4` | `double?` | Optional | A decimal representation of the location’s fourth tax rate. See the example in the description of Tax1. |
| `Tax5` | `double?` | Optional | A decimal representation of the location’s fifth tax rate. See the example in the description of Tax1. |
| `TotalNumberOfRatings` | `int?` | Optional | The number of reviews that clients have left for this location. |
| `AverageRating` | `double?` | Optional | The average rating for the location, out of five stars. |
| `TotalNumberOfDeals` | `long?` | Optional | The number of distinct introductory pricing options available for purchase at this location. |

## Example (as JSON)

```json
{
  "AdditionalImageURLs": [
    "AdditionalImageURLs4"
  ],
  "Address": "Address2",
  "Address2": "Address24",
  "Amenities": [
    {
      "Id": 214,
      "Name": "Name8"
    },
    {
      "Id": 214,
      "Name": "Name8"
    },
    {
      "Id": 214,
      "Name": "Name8"
    }
  ],
  "BusinessDescription": "BusinessDescription8"
}
```

