
# Cancel Single Class Request

## Structure

`CancelSingleClassRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClassID` | `long?` | Optional | Class ID to lookup. |
| `HideCancel` | `bool?` | Optional | When `true`, indicates that this class is hidden when cancelled.<br>When `false`, indicates that this class is not hidden when cancelled. |
| `SendClientEmail` | `bool?` | Optional | When `true`, sends the client an automatic email about the cancellation, if the client has opted to receive email. |
| `SendStaffEmail` | `bool?` | Optional | When `true`, sends the staff an automatic email about the cancellation, if the staff has opted to receive email. |

## Example (as JSON)

```json
{
  "ClassID": 124,
  "HideCancel": false,
  "SendClientEmail": false,
  "SendStaffEmail": false
}
```

