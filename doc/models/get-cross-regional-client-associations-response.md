
# Get Cross Regional Client Associations Response

## Structure

`GetCrossRegionalClientAssociationsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaginationResponse` | [`PaginationResponse`](../../doc/models/pagination-response.md) | Optional | Contains information about the pagination to use. |
| `CrossRegionalClientAssociations` | [`List<CrossRegionalClientAssociation>`](../../doc/models/cross-regional-client-association.md) | Optional | Contains information about the client’s cross regional associations. |

## Example (as JSON)

```json
{
  "PaginationResponse": {
    "RequestedLimit": 22,
    "RequestedOffset": 0,
    "PageSize": 172,
    "TotalResults": 112
  },
  "CrossRegionalClientAssociations": [
    {
      "SiteId": 80,
      "ClientId": "ClientId0",
      "UniqueId": 202,
      "SiteIsActive": false
    },
    {
      "SiteId": 80,
      "ClientId": "ClientId0",
      "UniqueId": 202,
      "SiteIsActive": false
    }
  ]
}
```

