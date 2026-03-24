
# Get Staff Appointments Request

## Structure

`GetStaffAppointmentsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AppointmentIds` | `List<int>` | Optional | A list of the requested appointment IDs. |
| `LocationIds` | `List<int>` | Optional | A list of the requested location IDs. |
| `StartDate` | `DateTime?` | Optional | The start date of the requested date range. If omitted, the default is used.<br><br />Default: **today's date** |
| `EndDate` | `DateTime?` | Optional | The end date of the requested date range.<br><br />Default: **StartDate** |
| `StaffIds` | `List<long>` | Optional | List of staff IDs to be returned. Omit parameter to return staff appointments for all staff. |
| `ClientId` | `string` | Optional | The client ID to be returned. |
| `UseSiteSettingsStaffName` | `bool?` | Optional | When `true`, the staff DisplayName will be populated based on site-level settings.<br>When `false` or omitted, the staff DisplayName will contain only the FirstName. |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "AppointmentIds": [
    222,
    223,
    224
  ],
  "LocationIds": [
    86
  ],
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "StaffIds": [
    113,
    114
  ]
}
```

