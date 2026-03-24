
# Substitute Class Teacher Request

## Structure

`SubstituteClassTeacherRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClassId` | `int` | Required | The ID of the class to which a substitute teacher needs to be assigned. |
| `StaffId` | `long` | Required | The staff ID of the teacher to substitute. |
| `OverrideConflicts` | `bool?` | Optional | When `true`, overrides any conflicts in the schedule. |
| `SendClientEmail` | `bool?` | Optional | When `true`, sends the client an automatic email about the substitution, if the client has opted to receive email. |
| `SendOriginalTeacherEmail` | `bool?` | Optional | When `true`, sends the originally scheduled teacher an automatic email about the substitution. |
| `SendSubstituteTeacherEmail` | `bool?` | Optional | When `true`, sends the substituted teacher an automatic email about the substitution. |

## Example (as JSON)

```json
{
  "ClassId": 242,
  "StaffId": 84,
  "OverrideConflicts": false,
  "SendClientEmail": false,
  "SendOriginalTeacherEmail": false,
  "SendSubstituteTeacherEmail": false
}
```

