
# Availability 1

The availability of a specific staff

## Structure

`Availability1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int?` | Optional | Id of the availability |
| `Staff` | [`Staff1`](../../doc/models/staff-1.md) | Optional | - |
| `SessionType` | [`SessionType1`](../../doc/models/session-type-1.md) | Optional | - |
| `Programs` | [`List<Program1>`](../../doc/models/program-1.md) | Optional | Availabilities program list. |
| `StartDateTime` | `DateTime?` | Optional | Availabilities start date and time. |
| `EndDateTime` | `DateTime?` | Optional | Availabilities end date and time. |
| `BookableEndDateTime` | `DateTime?` | Optional | Availabilities bookable end date and time. |
| `Location` | [`Location1`](../../doc/models/location-1.md) | Optional | - |
| `PrepTime` | `int?` | Optional | Appointment prep time |
| `FinishTime` | `int?` | Optional | Appointment finish time |
| `IsMasked` | `bool?` | Optional | - |
| `ShowPublic` | `bool?` | Optional | - |
| `ResourceAvailabilities` | [`List<ResourceAvailability1>`](../../doc/models/resource-availability-1.md) | Optional | List of resource availabilities that can be booked with this session type. |

## Example (as JSON)

```json
{
  "Id": 176,
  "Staff": {
    "Id": 176,
    "FirstName": "FirstName6",
    "LastName": "LastName6",
    "DisplayName": "DisplayName4",
    "Email": "Email6"
  },
  "SessionType": {
    "Type": "DropIn",
    "DefaultTimeLength": 30,
    "StaffTimeLength": 52,
    "ProgramId": 60,
    "NumDeducted": 64
  },
  "Programs": [
    {
      "CancelOffset": 182,
      "Id": 192,
      "Name": "Name8",
      "ScheduleType": "Appointment",
      "ContentFormat": "Mindbody"
    }
  ],
  "StartDateTime": "2016-03-13T12:52:32.123Z"
}
```

