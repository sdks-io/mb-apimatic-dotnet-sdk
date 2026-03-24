
# Update Pricing Option Request

To Update pricing option data

## Structure

`UpdatePricingOptionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductId` | `double` | Required | The id of the pricing option (legacy Id in mongo db) |
| `Name` | `string` | Optional | Pricing option name.<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `100` |
| `Price` | `double?` | Optional | Price of this Pricing option. |
| `OnlinePrice` | `double?` | Optional | Online price of this Pricing option. |
| `Count` | `int?` | Optional | Number of sessions for this pricing option<br><br>**Constraints**: `>= 1`, `<= 2147483647` |
| `SellOnline` | `bool?` | Optional | Whether this pricing option sell online or not |
| `RevenueCategory` | `string` | Optional | Revenue Category of this pricing option<br><br>**Constraints**: *Minimum Length*: `0`, *Maximum Length*: `35` |
| `Discontinued` | `bool?` | Optional | Whether this pricing option active or inactive |
| `MembershipId` | `int?` | Optional | The ID of the membership required to purchase the pricing option<br>Default is -1 and will not update Membership if it is not passed in body |
| `IsThirdPartyDiscountPricing` | `bool?` | Optional | Is this pricing option sold at discounted rates by third-parties<br>Once set to true it cannot be changed |
| `Priority` | `string` | Optional | The priority of the pricing option<br>Priority can be set to Low(-1), Medium (0), High(1) |
| `SellAtLocationIds` | `List<int>` | Optional | The location IDs where this pricing option is sold<br>(default is null and will not update SellAtLocation if it is not passed in body) |
| `UseAtLocationIds` | `List<int>` | Optional | The location IDs where this pricing option is used<br>(default is null and will not update UseAtLocation if it is not passed in body) |
| `ExpirationUnit` | `string` | Optional | The Expiration unit, either Days or Months |
| `ExpirationLength` | `int?` | Optional | The number of days or months that the pricing option is active for.<br><br>**Constraints**: `>= 1`, `<= 32767` |
| `ExpirationType` | `string` | Optional | The date the pricing option begins its activation,<br>either the SaleDate or DateOfClientFirstVisit |
| `RestrictedMembershipIds` | `List<int>` | Optional | This pricing option can be used under these memberships only<br>If null/empty then not restricted to any membership |

## Example (as JSON)

```json
{
  "ProductId": 111.88,
  "Name": "Name8",
  "Price": 35.12,
  "OnlinePrice": 69.64,
  "Count": 30,
  "SellOnline": false
}
```

