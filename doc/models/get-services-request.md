
# Get Services Request

## Structure

`GetServicesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProgramIds` | `List<int>` | Optional | Filters to pricing options with the specified program IDs. |
| `SessionTypeIds` | `List<int>` | Optional | Filters to the pricing options with the specified session types IDs. |
| `ServiceIds` | `List<string>` | Optional | Filters to the pricing options with the specified IDs. In this context, service and pricing option are used interchangeably. These are the `PurchasedItems[].Id` returned from GET Sales. |
| `ClassId` | `int?` | Optional | Filters to the pricing options for the specified class ID. |
| `ClassScheduleId` | `int?` | Optional | Filters to the pricing options for the specified class schedule ID. |
| `SellOnline` | `bool?` | Optional | When `true`, filters the pricing options to display only those available for online purchase.<br>This parameter is only applicable in Business Mode (when a staff authentication header is included) and ignored in Consumer Mode (when no authentication header is passed).<br><br />Default: `false` (for staff users)<br><br />Business Mode: This parameter controls the filtering behavior. Staff users can set this to `true`<br>to show only pricing options that can be sold online, or `false` to show all available pricing options.<br><br />Consumer Mode: This value is automatically set to `true` and cannot be overridden,<br>ensuring consumers only see pricing options available for online purchase. |
| `LocationId` | `int?` | Optional | When specified, for each returned pricing option, `TaxRate` and `TaxIncluded` are calculated according to the specified location. Note that this does not filter results to only services provided at the given location, and for locations where Value-Added Tax (VAT) rules apply, the `TaxRate` is set to zero. |
| `HideRelatedPrograms` | `bool?` | Optional | When `true`, indicates that pricing options of related programs are omitted from the response.<br /><br>Default: **false** |
| `StaffId` | `long?` | Optional | Sets `Price` and `OnlinePrice` to the particular pricing of a specific staff member, if allowed by the business. |
| `IncludeDiscontinued` | `bool?` | Optional | When `true`, indicates that the filtered pricing option list includes discontinued pricing options.<br /><br>Default: **false** |
| `IncludeSaleInContractOnly` | `bool?` | Optional | When `true`, indicates that the filtered pricing option list includes sale in contract only pricing options.<br /><br>Default: **false** |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ProgramIds": [
    54
  ],
  "SessionTypeIds": [
    68
  ],
  "ServiceIds": [
    "ServiceIds3"
  ],
  "ClassId": 162,
  "ClassScheduleId": 108
}
```

