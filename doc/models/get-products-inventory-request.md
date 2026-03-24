
# Get Products Inventory Request

## Structure

`GetProductsInventoryRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductIds` | `List<string>` | Optional | When included, the response only contains details about the specified product Ids. |
| `LocationIds` | `List<int>` | Optional | When included, the response only contains details about the specified location Ids. |
| `BarcodeIds` | `List<string>` | Optional | When included, the response only contains details about the specified Barcode Ids. |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ProductIds": [
    "ProductIds2"
  ],
  "LocationIds": [
    100
  ],
  "BarcodeIds": [
    "BarcodeIds4"
  ],
  "Limit": 172,
  "Offset": 106
}
```

