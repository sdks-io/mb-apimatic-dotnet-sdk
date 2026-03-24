
# Get Products Request

Represents a request to get products with optional filters.

## Structure

`GetProductsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductIds` | `List<string>` | Optional | The barcode number of the product to be filter by. |
| `SearchText` | `string` | Optional | A search filter, used for searching by term. |
| `CategoryIds` | `List<int>` | Optional | A list of revenue category IDs to filter by. Use this ID when calling the GET Categories endpoint. |
| `SubCategoryIds` | `List<int>` | Optional | A list of subcategory IDs to filter by. Use this ID when calling the GET Categories endpoint. |
| `SecondaryCategoryIds` | `List<int>` | Optional | A list of secondary categories to filter by. Use this ID when calling the GET Categories endpoint. |
| `SellOnline` | `bool?` | Optional | When `true`, only products that can be sold online are returned.<br /><br>When `false`, all products are returned.<br /><br>Default: **false** |
| `LocationId` | `int?` | Optional | The location ID to use to determine the tax for the products that this request returns.<br /><br>Default: **online store** |
| `Limit` | `int?` | Optional | Number of results to include, defaults to 100 |
| `Offset` | `int?` | Optional | Page offset, defaults to 0. |

## Example (as JSON)

```json
{
  "ProductIds": [
    "ProductIds2"
  ],
  "SearchText": "SearchText0",
  "CategoryIds": [
    247,
    248,
    249
  ],
  "SubCategoryIds": [
    178,
    179
  ],
  "SecondaryCategoryIds": [
    52,
    53,
    54
  ]
}
```

