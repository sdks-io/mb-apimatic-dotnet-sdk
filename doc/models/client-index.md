
# Client Index

A client index.

## Structure

`ClientIndex`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int?` | Optional | The unique ID of the client index. |
| `Name` | `string` | Optional | The name of the client index. |
| `RequiredBusinessMode` | `bool?` | Optional | When `true`, indicates that the index is required when creating profiles in business mode. |
| `RequiredConsumerMode` | `bool?` | Optional | When `true`, indicates that the index is required when creating profiles in consumer mode. |
| `Values` | [`List<ClientIndexValue>`](../../doc/models/client-index-value.md) | Optional | Contains a list with a single object representing the index value assigned to the client index. |
| `Action` | [`Action8Enum?`](../../doc/models/action-8-enum.md) | Optional | The action performed on this object. |

## Example (as JSON)

```json
{
  "Id": 214,
  "Name": "Name4",
  "RequiredBusinessMode": false,
  "RequiredConsumerMode": false,
  "Values": [
    {
      "Active": false,
      "Id": 34,
      "Name": "Name4"
    },
    {
      "Active": false,
      "Id": 34,
      "Name": "Name4"
    }
  ]
}
```

