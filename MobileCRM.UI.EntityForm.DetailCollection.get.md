Asynchronously returns requested sales entity detail (e.g. Order detail)

## Arguments

**Argument** | **Type** | Description
---|---|---
**index** | **Number** | An index of requested item.
**callback** | **function(MobileCRM.DynamicEntity)** | The callback function that is called asynchronously with the <see cref="MobileCRM.DynamicEntity">MobileCRM.DynamicEntity</see> object as argument.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to update the order detail quantity.

```javascript
function increaseQuantity(orderDetailIndex, increment) {
	MobileCRM.UI.EntityForm.DetailCollection.get(orderDetailIndex, function (detail) {
		/// <param name="detail" type="MobileCRM.DynamicEntity"/>
		// work with numbers, not strings!
		detail.properties["quantity"] = new Number(detail.properties["quantity"]) + new Number(increment);
		// Update the SalesOrderDetail entity in order details collection
		detail.update();
	}, MobileCRM.bridge.alert);
}
```