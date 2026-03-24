
# Product

Represents a product.

## Structure

`Product`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductId` | `int?` | Optional | The unique ID associated with product. |
| `Id` | `string` | Optional | The barcode number of the product. This is the `PurchasedItems[].BarcodeId` returned from GET Sales. |
| `CategoryId` | `int?` | Optional | The revenue category ID of the product. Use this ID when calling the GET Categories endpoint. |
| `SubCategoryId` | `int?` | Optional | The SubCategory ID of the product. Use this ID when calling the GET Categories endpoint. |
| `SecondaryCategoryId` | `int?` | Optional | The SecondaryCategory ID of the product. Use this ID when calling the GET Categories endpoint. |
| `Price` | `double?` | Optional | The price of the product. |
| `TaxIncluded` | `double?` | Optional | If tax inclusive-pricing is enabled, this field shows how much tax was added to the price. To fetch this value `LocationId` must be passed as a query parameter. |
| `TaxRate` | `double?` | Optional | The tax rate that was applied to this purchase. To fetch this value `LocationId` must be passed as a query parameter. |
| `GroupId` | `int?` | Optional | The unique ID of the product group. |
| `Name` | `string` | Optional | The name of the product. |
| `OnlinePrice` | `double?` | Optional | The online price of the product. |
| `ShortDescription` | `string` | Optional | A short text description of the product. |
| `LongDescription` | `string` | Optional | A long, more detailed text description of the product. |
| `TypeGroup` | `int?` | Optional | The Type group of the product. |
| `SupplierId` | `int?` | Optional | The unique ID of the supplier of product. |
| `SupplierName` | `string` | Optional | The Supplier Name of the product. |
| `ImageURL` | `string` | Optional | The URL of the image associated with this product. |
| `Color` | [`Color`](../../doc/models/color.md) | Optional | A color used by products. |
| `Size` | [`Size`](../../doc/models/size.md) | Optional | - |
| `ManufacturerId` | `string` | Optional | The ID number attributed to the product by the manufacturer. |

## Example (as JSON)

```json
{
  "ProductId": 172,
  "Id": "Id0",
  "CategoryId": 128,
  "SubCategoryId": 164,
  "SecondaryCategoryId": 118
}
```

