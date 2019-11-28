This example demonstrates how to remove the detail item from the detail view by its name.

```javascript
function removeItem(itemName) {
	MobileCRM.UI.EntityForm.requestObject(
		function (entityForm) {
			var detailView = entityForm.getDetailView("General");
			var items = detailView.items;
			for (var i in items) {
				if (items[i].name == itemName) {
					detailView.removeItem(i);
					return;
				}
			}
		},
		MobileCRM.bridge.alert
	);
}
```