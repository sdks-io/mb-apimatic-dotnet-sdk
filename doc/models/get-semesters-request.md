
# Get Semesters Request

Get Semesters Request Model

## Structure

`GetSemestersRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SemesterIDs` | `List<int>` | Optional | The requested semester IDs. |
| `StartDate` | `DateTime?` | Optional | The start date for the range. All semesters that are on or after this day.<br>Default: **today’s date** |
| `EndDate` | `DateTime?` | Optional | The end date for the range. All semesters that are on or before this day.<br>Default: **StartDate** |
| `Active` | `bool?` | Optional | When true, the response only contains semesters which are activated. When false, only deactivated semesters are returned.<br>Default: **All semesters** |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "SemesterIDs": [
    157
  ],
  "StartDate": "2016-03-13T12:52:32.123Z",
  "EndDate": "2016-03-13T12:52:32.123Z",
  "Active": false,
  "Limit": 220
}
```

