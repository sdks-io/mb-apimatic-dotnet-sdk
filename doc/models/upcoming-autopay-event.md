
# Upcoming Autopay Event

## Structure

`UpcomingAutopayEvent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientContractId` | `int?` | Optional | The ID of the contract. |
| `ChargeAmount` | `double?` | Optional | The amount charged. |
| `Subtotal` | `double?` | Optional | Subtotal before tax. |
| `Tax` | `double?` | Optional | Tax amount. |
| `PaymentMethod` | [`PaymentMethodEnum?`](../../doc/models/payment-method-enum.md) | Optional | The payment method. |
| `ScheduleDate` | `DateTime?` | Optional | The date and time of the next payment. |
| `ProductId` | `int?` | Optional | The product id. |

## Example (as JSON)

```json
{
  "ClientContractId": 28,
  "ChargeAmount": 36.94,
  "Subtotal": 66.48,
  "Tax": 77.72,
  "PaymentMethod": "DebitAccount"
}
```

