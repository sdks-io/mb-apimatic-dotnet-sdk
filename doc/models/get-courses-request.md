
# Get Courses Request

This is the request class for the get courses API

## Structure

`GetCoursesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LocationIDs` | `List<int>` | Optional | Return only courses that are available for the specified LocationIds. |
| `CourseIDs` | `List<long>` | Optional | Return only courses that are available for the specified CourseIds. |
| `StaffIDs` | `List<long>` | Optional | Return only courses that are available for the specified StaffIds. |
| `ProgramIDs` | `List<int>` | Optional | Return only courses that are available for the specified ProgramIds. |
| `StartDate` | `DateTime?` | Optional | The start date range. Any active courses that are on or after this day.<br><br />(optional) Defaults to today. |
| `EndDate` | `DateTime?` | Optional | The end date range. Any active courses that are on or before this day.<br><br />(optional) Defaults to StartDate. |
| `SemesterIDs` | `List<int>` | Optional | Return only courses that are available for the specified SemesterIds. |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "LocationIDs": [
    129,
    130
  ],
  "CourseIDs": [
    81,
    82
  ],
  "StaffIDs": [
    209,
    210,
    211
  ],
  "ProgramIDs": [
    228
  ],
  "StartDate": "2016-03-13T12:52:32.123Z"
}
```

