Constructs an instance of <see cref="MobileCRM.UI.DetailViewItems.DurationItem">MobileCRM.UI.DetailViewItems.DurationItem</see> object.

## Arguments

**Argument** | **Type** | Description
---|---|---
**name** | **String** | Defines the item name.
**label** | **String** | Defines the item label.

This example demonstrates how to get detail view and create new DurationItem.

```javascript
MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
	var detailView = entityForm.getDetailView("General");
	var item = detailView.getItemByName("EventDuration");
	if (item)
		item.value = 65; // value is in seconds.
	else {
		item = new MobileCRM.UI.DetailViewItems.DurationItem("EventDuration", "Duration");
		item.value = 65;
		detailView.insertItem(item, -1); // Place item as the last one.
	}
}, MobileCRM.bridge.alert, null);
MobileCRM.UI.EntityForm.onChange(function (entityForm) {
	if (entityForm.context.changedItem == "EventDuration") {
		var detailView = entityForm.getDetailView("General");
		var item = detailView.getItemByName("EventDuration");
		MobileCRM.bridge.alert(item.value + " seconds."); // Show an alert with changed duration in seconds.
	}
}, MobileCRM.bridge.alert, null);
```