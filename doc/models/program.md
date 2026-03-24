
# Program

## Structure

`Program`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int?` | Optional | The service category’s ID. |
| `Name` | `string` | Optional | The name of this service category. |
| `ScheduleType` | [`ScheduleTypeEnum?`](../../doc/models/schedule-type-enum.md) | Optional | The service category’s schedule type. Possible values are:<br><br>* All<br>* Class<br>* Enrollment<br>* Appointment<br>* Resource<br>* Arrival |
| `CancelOffset` | `int?` | Optional | The offset to use for the service category. |
| `ContentFormats` | `List<string>` | Optional | The content delivery platform(s) used by the service category. Possible values are:<br><br>* InPerson<br>* Livestream:Mindbody<br>* Livestream:Other |
| `PricingRelationships` | [`PricingRelationships`](../../doc/models/pricing-relationships.md) | Optional | - |

## Example (as JSON)

```json
{
  "Id": 104,
  "Name": "Name0",
  "ScheduleType": "Arrival",
  "CancelOffset": 94,
  "ContentFormats": [
    "ContentFormats1",
    "ContentFormats2"
  ]
}
```

