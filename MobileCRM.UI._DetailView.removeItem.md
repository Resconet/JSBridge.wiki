[v8.0] Removes the item from this detailed view.

## Arguments

**Argument** | **Type** | Description
---|---|---
**index** | **Number** | An index of the item which has to be removed.

This example demonstrates how to remove the detail item from the detail view by its name.

```javascript
function removeItem(itemName) {
	MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
		var detailView = entityForm.getDetailView("General");
		var items = detailView.items;
		for (var i in items) {
			if (items[i].name == itemName) {
				detailView.removeItem(i);
				return;
			}
		}
	}, MobileCRM.bridge.alert);
}
```