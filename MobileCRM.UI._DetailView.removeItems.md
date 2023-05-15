[v8.0] Removes all items from this detailed view.

## Arguments

**Argument** | **Type** | Description
---|---|---
**indexes** | **Array** | An array of item indexes that has to be removed.

This example demonstrates how to remove detail items with name 'SaveLink' and 'TextItem' from the detail view if exists.

```javascript
MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
	var detailView = entityForm.getDetailView("General");
	var items = detailView.items;
	var indexes = [];
	for (var i in items) {
		if (items[i].name == "SaveLink")
			indexes.push(i);
		else if (items[i].name == "TextItem")
			indexes.push(i);
		else if (indexes.length == 2)
			break;
	}
	detailView.removeiItems(indexes);
}, MobileCRM.bridge.alert);
```