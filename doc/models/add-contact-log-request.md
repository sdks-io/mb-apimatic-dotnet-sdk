
# Add Contact Log Request

## Structure

`AddContactLogRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientId` | `string` | Required | The ID of the client whose contact log is being added. |
| `AssignedToStaffId` | `long?` | Optional | The ID of the staff member to whom the contact log is assigned. |
| `Text` | `string` | Optional | The body of the contact log. |
| `FollowupByDate` | `DateTime?` | Optional | The date by which the assigned staff member should complete this contact log. |
| `ContactMethod` | `string` | Required | How the client wants to be contacted. |
| `ContactName` | `string` | Optional | The name of the person to be contacted by the assigned staff member. |
| `IsComplete` | `bool?` | Optional | When `true`, indicates that the contact log is complete.<br>When `false`, indicates the contact log isn’t complete. |
| `Comments` | `List<string>` | Optional | Any comments on the contact log. |
| `Types` | [`List<AddContactLogType>`](../../doc/models/add-contact-log-type.md) | Optional | The contact log types used to tag this contact log. |
| `Test` | `bool?` | Optional | When `true`, indicates that this is a test request and no data is inserted into the subscriber’s database.<br /><br>When `false`, the database is updated. |

## Example (as JSON)

```json
{
  "ClientId": "ClientId4",
  "AssignedToStaffId": 142,
  "Text": "Text2",
  "FollowupByDate": "2016-03-13T12:52:32.123Z",
  "ContactMethod": "ContactMethod6",
  "ContactName": "ContactName2",
  "IsComplete": false
}
```

