
# Get Sites Request

## Structure

`GetSitesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SiteIds` | `List<int>` | Optional | List of the requested site IDs. When omitted, returns all sites that the source has access to. |
| `IncludeLeadChannels` | `bool?` | Optional | This is an optional parameter to get lead channels for a Site. |
| `IncludePerStaffPricing` | `bool?` | Optional | Include whether or not studios have per staff pricing enabled. |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "SiteIds": [
    251,
    252,
    253
  ],
  "IncludeLeadChannels": false,
  "IncludePerStaffPricing": false,
  "Limit": 26,
  "Offset": 92
}
```

