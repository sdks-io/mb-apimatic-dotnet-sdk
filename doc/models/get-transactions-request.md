
# Get Transactions Request

Transactions Request

## Structure

`GetTransactionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SaleId` | `long?` | Optional | Filters the transaction results with the ID number associated with the sale. |
| `TransactionId` | `int?` | Optional | Filters the transaction results with the ID number generated when the sale is processed. |
| `ClientId` | `long?` | Optional | Filters results to the requested client ID. |
| `LocationId` | `int?` | Optional | Filters the transaction results with the ID number associated with the location of the sale. |
| `Status` | `string` | Optional | Filters the transaction results by the estimated transaction status. |
| `TransactionStartDateTime` | `DateTime?` | Optional | Filters the transaction results that happpened after this date and time.<br>Default: **today’s date** |
| `TransactionEndDateTime` | `DateTime?` | Optional | Filters the transaction results that happpened before this date and time.<br>Default: **today’s date** |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "SaleId": 2,
  "TransactionId": 192,
  "ClientId": 6,
  "LocationId": 146,
  "Status": "Status0"
}
```

