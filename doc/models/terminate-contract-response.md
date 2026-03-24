
# Terminate Contract Response

## Structure

`TerminateContractResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Contract` | [`ClientContract`](../../doc/models/client-contract.md) | Optional | A client contract. |

## Example (as JSON)

```json
{
  "Contract": {
    "AgreementDate": "2016-03-13T12:52:32.123Z",
    "AutopayStatus": "Active",
    "AutoRenewing": false,
    "FirstAutoPay": 184.84,
    "LastAutoPay": 33.18
  }
}
```

