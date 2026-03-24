
# Get Cross Regional Client Associations Request

## Structure

`GetCrossRegionalClientAssociationsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UniqueClientId` | `long?` | Optional | Looks up the cross regional associations by the unique client’s ID.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId' OR the 'Email'.<br>'UniqueClientId' takes precedence when provided. If not, but both 'ClientId' and 'Email' are provided, 'ClientId' is used by default. |
| `ClientId` | `string` | Optional | Looks up the cross regional associations by the client’s ID. |
| `Email` | `string` | Optional | Looks up the cross regional associations by the client’s email address. |
| `FirstName` | `string` | Optional | First name (used for email queries) |
| `LastName` | `string` | Optional | Last name (used for email queries) |
| `V2` | `bool?` | Optional | Use newer method |
| `ExcludeInactiveSites` | `bool?` | Optional | Used to exclude inactive and deleted sites from the results.<br>When this flag is set to `true`, client profiles associated with inactive and deleted sites are not getting returned.<br>When this flag is set to `false`,client profiles associated with inactive and deleted sites are getting returned.<br>Default: **true** |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "UniqueClientId": 160,
  "ClientId": "ClientId8",
  "Email": "Email0",
  "FirstName": "FirstName0",
  "LastName": "LastName0"
}
```

