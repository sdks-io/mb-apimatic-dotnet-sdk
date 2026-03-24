
# Get Resources Request

## Structure

`GetResourcesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResourceIds` | `List<int>` | Optional | Filter on resourceIds |
| `LocationIds` | `List<int>` | Optional | Filter by location ids (optional) |
| `ScheduleTypes` | [`List<ScheduleType4Enum>`](../../doc/models/schedule-type-4-enum.md) | Optional | Filter by schedule types (optional) |
| `ProgramIds` | `List<int>` | Optional | Filter by program ids (optional) |
| `IncludeInactive` | `bool?` | Optional | Enable to include inactive |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ResourceIds": [
    220
  ],
  "LocationIds": [
    226,
    227,
    228
  ],
  "ScheduleTypes": [
    "Enrollment",
    "Appointment",
    "Resource"
  ],
  "ProgramIds": [
    248,
    249
  ],
  "IncludeInactive": false
}
```

