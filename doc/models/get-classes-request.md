
# Get Classes Request

## Structure

`GetClassesRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClassDescriptionIds` | `List<int>` | Optional | The requested class description IDs. |
| `ClassIds` | `List<int>` | Optional | The requested class IDs. |
| `ClassScheduleIds` | `List<int>` | Optional | The requested classSchedule Ids. |
| `StaffIds` | `List<long>` | Optional | The requested IDs of the teaching staff members. |
| `StartDateTime` | `DateTime?` | Optional | The requested start date for filtering. This also determines what you will see for the ‘BookingWindow’ StartDateTime in the response. For example, if you pass a StartDateTime that is on OR before the BookingWindow ‘Open’ days of the class, you will retrieve the actual ‘StartDateTime’ for the Booking Window. If you pass a StartDateTime that is after the BookingWindow ‘date’, then you will receive results based on that start date.<br>NOTE: ClassDate does not take Class Time into consideration. |
| `EndDateTime` | `DateTime?` | Optional | The requested end date for filtering.<br>NOTE: ClassDate does not take Class Time into consideration.<br><br />Default: **today’s date** |
| `ClientId` | `string` | Optional | The client ID of the client who is viewing this class list. Based on identity, the client may be able to see additional information, such as membership specials. |
| `UniqueClientId` | `long?` | Optional | The unique ID of the client who is viewing this class list. Based on identity, the client may be able to see additional information, such as membership specials.<br>Note: you need to provide the 'UniqueClientId' OR the 'ClientId'. If both are provided, the 'UniqueClientId' takes precedence. |
| `ProgramIds` | `List<int>` | Optional | A list of program IDs on which to base the search. |
| `SessionTypeIds` | `List<int>` | Optional | A list of session type IDs on which to base the search. |
| `LocationIds` | `List<int>` | Optional | A list of location IDs on which to base the search. |
| `SemesterIds` | `List<int>` | Optional | A list of semester IDs on which to base the search. |
| `HideCanceledClasses` | `bool?` | Optional | When `true`, canceled classes are removed from the response.<br /><br>When `false`, canceled classes are included in the response.<br /><br>Default: **false** |
| `SchedulingWindow` | `bool?` | Optional | When `true`, classes outside scheduling window are removed from the response.<br /><br>When `false`, classes are included in the response, regardless of the scheduling window.<br /><br>Default: **false** |
| `LastModifiedDate` | `DateTime?` | Optional | When included in the request, only records modified on or after the `LastModifiedDate` specified are included in the response. |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ClassDescriptionIds": [
    153,
    152,
    151
  ],
  "ClassIds": [
    177
  ],
  "ClassScheduleIds": [
    186
  ],
  "StaffIds": [
    65,
    66,
    67
  ],
  "StartDateTime": "2016-03-13T12:52:32.123Z"
}
```

