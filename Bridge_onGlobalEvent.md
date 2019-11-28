This example demonstrates how to use global event listener to handle the EntityFormClosed event for refreshing the product list on Order form after editing one of its product details.

```javascript
MobileCRM.bridge.onGlobalEvent("EntityFormClosed", function (closedEntityForm) {
	/// <param name='closedEntityForm' type='MobileCRM.UI.EntityForm'>An EntityForm object representing the form that was closed.</param>
	if (closedEntityForm.entity.entityName == "salesorderdetail")
		onProductChanged(closedEntityForm.entity.id);
}, true);
```