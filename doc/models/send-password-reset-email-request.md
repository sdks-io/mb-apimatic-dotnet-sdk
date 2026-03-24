
# Send Password Reset Email Request

Request to send a password reset email to a user

## Structure

`SendPasswordResetEmailRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserEmail` | `string` | Required | The user’s email address. The software uses this parameter as the username. |
| `UserFirstName` | `string` | Required | The user’s first name. The software uses this parameter to verify the user. |
| `UserLastName` | `string` | Required | The user’s last name. The software uses this parameter to verify the user. |

## Example (as JSON)

```json
{
  "UserEmail": "UserEmail6",
  "UserFirstName": "UserFirstName0",
  "UserLastName": "UserLastName6"
}
```

