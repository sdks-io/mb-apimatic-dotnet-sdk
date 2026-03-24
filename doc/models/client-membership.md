
# Client Membership

## Structure

`ClientMembership`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RestrictedLocations` | [`List<Location>`](../../doc/models/location.md) | Optional | The locations that the membership is restricted to, if any.<br>Please note that client memberships with location restrictions can only be used to pay for scheduled services at the site to which they belong. Memberships with location restrictions can not be used to pay for scheduled services at other sites within an organization. |
| `IconCode` | `string` | Optional | Text code that represents the `MembershipIcon`. |
| `MembershipId` | `int?` | Optional | The membership's ID. |
| `ActiveDate` | `DateTime?` | Optional | The date that this pricing option became active and could be used to pay for services. |
| `Count` | `int?` | Optional | The number of service sessions this pricing option contained when first purchased. |
| `Current` | `bool?` | Optional | When `true`, there are service sessions remaining on the pricing option that can be used pay for the current session.<br /><br>When `false`, the client cannot use this pricing option to pay for other services. |
| `ExpirationDate` | `DateTime?` | Optional | The date when the pricing option expires and can no longer be used to pay for services, even if unused service sessions remain on the option; expressed as UTC. |
| `Id` | `long?` | Optional | The unique ID assigned to this pricing option, specific to when it was purchased by the client. |
| `ProductId` | `int?` | Optional | The unique ID of this pricing option, not specific to any client's purchase of it. |
| `Name` | `string` | Optional | The name of this pricing option. |
| `PaymentDate` | `DateTime?` | Optional | The date on which the client paid for this pricing option. |
| `Program` | [`Program`](../../doc/models/program.md) | Optional | - |
| `Remaining` | `int?` | Optional | The number of service sessions remaining in the pricing option that can still be used. |
| `SiteId` | `int?` | Optional | The ID of the subscriber site associated with this pricing option. |
| `Action` | [`Action1Enum?`](../../doc/models/action-1-enum.md) | Optional | The action taken. |
| `ClientID` | `string` | Optional | The Client ID assigned to this pricing option, specific to when it was purchased by the client. |
| `Returned` | `bool?` | Optional | Identification for purchased service is returned or not. |

## Example (as JSON)

```json
{
  "RestrictedLocations": [
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs0",
        "AdditionalImageURLs9"
      ],
      "Address": "Address4",
      "Address2": "Address26",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription0"
    },
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs0",
        "AdditionalImageURLs9"
      ],
      "Address": "Address4",
      "Address2": "Address26",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription0"
    },
    {
      "AdditionalImageURLs": [
        "AdditionalImageURLs0",
        "AdditionalImageURLs9"
      ],
      "Address": "Address4",
      "Address2": "Address26",
      "Amenities": [
        {
          "Id": 214,
          "Name": "Name8"
        },
        {
          "Id": 214,
          "Name": "Name8"
        }
      ],
      "BusinessDescription": "BusinessDescription0"
    }
  ],
  "IconCode": "IconCode0",
  "MembershipId": 214,
  "ActiveDate": "2016-03-13T12:52:32.123Z",
  "Count": 214
}
```

