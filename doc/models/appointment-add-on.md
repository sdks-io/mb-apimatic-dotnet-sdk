
# Appointment Add On

## Structure

`AppointmentAddOn`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `int?` | Optional | The ID of this add-on. |
| `Name` | `string` | Optional | The name of this add-on. |
| `NumDeducted` | `int?` | Optional | The number of sessions that this add-on deducts from the pricing option used to pay for this add-on. |
| `CategoryId` | `int?` | Optional | This ID of this add-on’s category. |
| `Category` | `string` | Optional | The name of this add-on’s category. |

## Example (as JSON)

```json
{
  "Id": 18,
  "Name": "Name0",
  "NumDeducted": 98,
  "CategoryId": 68,
  "Category": "Category8"
}
```

