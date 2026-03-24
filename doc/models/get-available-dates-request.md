
# Get Available Dates Request

## Structure

`GetAvailableDatesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SessionTypeId` | `int` | Required | required requested session type ID. |
| `LocationId` | `int?` | Optional | optional requested location ID. |
| `StaffId` | `long?` | Optional | optional requested staff ID. |
| `StartDate` | `DateTime?` | Optional | The start date of the requested date range. If omitted, the default is used.<br><br />Default: **today’s date** |
| `EndDate` | `DateTime?` | Optional | The end date of the requested date range.<br><br />Default: **StartDate** |

## Example (as JSON)

```json
{
  "SessionTypeId": 14,
  "LocationId": 170,
  "StaffId": 120,
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z"
}
```

