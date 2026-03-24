
# Get Resource Availabilities Request

## Structure

`GetResourceAvailabilitiesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StartDate` | `DateTime?` | Optional | Start time |
| `EndDate` | `DateTime?` | Optional | End date. If default, StartDate is used. |
| `ResourceIds` | `List<int>` | Optional | Filter on resourceIds |
| `LocationIds` | `List<int>` | Optional | Filter by location ids (optional) |
| `ScheduleTypes` | [`List<ScheduleType4Enum>`](../../doc/models/schedule-type-4-enum.md) | Optional | Filter by schedule types (optional) |
| `ProgramIds` | `List<int>` | Optional | Filter by program ids (optional) |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "ResourceIds": [
    52,
    53
  ],
  "LocationIds": [
    210,
    211
  ],
  "ScheduleTypes": [
    "All",
    "Class"
  ]
}
```

