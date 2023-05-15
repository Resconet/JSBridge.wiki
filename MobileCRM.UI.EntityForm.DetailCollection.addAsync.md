[v10.0] Appends the product into sales order collection.

Resulting <see cref="MobileCRM.DynamicEntity">MobileCRM.DynamicEntity</see> object implements method &quot;update&quot; which can be used to update the entity properties in the sales detail collection.

## Arguments

**Argument** | **Type** | Description
---|---|---
**product** | **MobileCRM.Reference** | A reference of the product to be appended.
**quantity** | **Number** | Product quantity.

This example demonstrates how to add a new product with given quantity into order details.

```javascript
// WARNING: async/await pattern requires ECMAScript 6 and it's not supported on Internet Explorer.
// It's supported by all modern browsers including mobile version of Chrome and Safari (requires Android 5+ and iOS 10+).
function addNewProduct(productId, quantity) {
	return __awaiter(this, void 0, void 0, function* () {
		try {
			var productRef = new MobileCRM.Reference("product", productId);
			var orderDetail = yield MobileCRM.UI.EntityForm.DetailCollection.addAsync(productRef, quantity);
			MobileCRM.bridge.alert("Product added");
		}
		catch (err) {
			MobileCRM.bridge.alert(err);
		}
	});
}
```