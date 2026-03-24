
# Get Class Descriptions Request

## Structure

`GetClassDescriptionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClassDescriptionId` | `int?` | Optional | The ID of the requested client. |
| `ProgramIds` | `List<int>` | Optional | A list of requested program IDs. |
| `StartClassDateTime` | `DateTime?` | Optional | Filters the results to class descriptions for scheduled classes that happen on or after the given date and time. |
| `EndClassDateTime` | `DateTime?` | Optional | Filters the results to class descriptions for scheduled classes that happen before the given date and time. |
| `StaffId` | `long?` | Optional | Filters results to class descriptions for scheduled classes taught by the given staff member. |
| `LocationId` | `int?` | Optional | Filters results to classes descriptions for schedule classes as the given location. |
| `IncludeInactive` | `bool?` | Optional | Includes inactive class descriptions, defaulting to true. When set to false, it filters out inactive class descriptions. |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ClassDescriptionId": 242,
  "ProgramIds": [
    186,
    187,
    188
  ],
  "StartClassDateTime": "2016-03-13T12:52:32.123Z",
  "EndClassDateTime": "2016-03-13T12:52:32.123Z",
  "StaffId": 136
}
```

