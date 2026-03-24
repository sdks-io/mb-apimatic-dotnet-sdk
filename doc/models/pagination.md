
# Pagination

Contains information about the pagination used.

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PageNumber` | `int?` | Optional | Page number of results in dataset. |
| `PageSize` | `int?` | Optional | Number of results returned in this response. |
| `TotalResultCount` | `int?` | Optional | Total number of results in dataset. |
| `TotalPageCount` | `int?` | Optional | Total number of page in dataset. |

## Example (as JSON)

```json
{
  "PageNumber": 54,
  "PageSize": 136,
  "TotalResultCount": 152,
  "TotalPageCount": 222
}
```

