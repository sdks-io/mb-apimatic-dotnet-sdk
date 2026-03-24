
# Session Type

SessionType contains information about the session types in a business.

## Structure

`SessionType`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | [`TypeEnum?`](../../doc/models/type-enum.md) | Optional | Contains the class description session type. Possible values are:<br><br>* All<br>* Class<br>* Enrollment<br>* Appointment<br>* Resource<br>* Media<br>* Arrival |
| `DefaultTimeLength` | `int?` | Optional | The default amount of time that a session of this type typically lasts. |
| `StaffTimeLength` | `int?` | Optional | The amount of time that a session of this type will last for a specific Staff (when applicable.) |
| `Id` | `int?` | Optional | This session type’s unique ID. |
| `Name` | `string` | Optional | The name of this session type. |
| `OnlineDescription` | `string` | Optional | The online description associated with the appointment. |
| `NumDeducted` | `int?` | Optional | The number of sessions that this session type deducts from the pricing option used to pay for this type of session. |
| `ProgramId` | `int?` | Optional | This session type’s service category ID. |
| `Category` | `string` | Optional | This session type’s category. |
| `CategoryId` | `int?` | Optional | This session type’s category ID. |
| `Subcategory` | `string` | Optional | This session type’s subcategory. |
| `SubcategoryId` | `int?` | Optional | This session type’s subcategory ID. |
| `AvailableForAddOn` | `bool?` | Optional | This session type’s Add On Flag. |

## Example (as JSON)

```json
{
  "Type": "Class",
  "DefaultTimeLength": 30,
  "StaffTimeLength": 52,
  "Id": 52,
  "Name": "Name8"
}
```

