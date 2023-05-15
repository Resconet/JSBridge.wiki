Constructs an instance of <see cref="MobileCRM.UI.DetailViewItems.DateTimeItem">MobileCRM.UI.DetailViewItems.DateTimeItem</see> object.

## Arguments

**Argument** | **Type** | Description
---|---|---
**name** | **String** | Defines the item name.
**label** | **String** | Defines the item label.

This example demonstrates how to get detail view and create new DateTimeItem.

```javascript
MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
	var detailView = entityForm.getDetailView("General");
	var dateItem = detailView.getItemByName("StartTime");
	if (dateItem)
		dateItem.value = new Date(); // Set current time
	else {
		dateItem = new MobileCRM.UI.DetailViewItems.DateTimeItem("StartTime", "Start Time");
		dateItem.value = new Date(); // Set current time
		dateItem.parts = 1;
		detailView.insertItem(dateItem, -1); // Place the item as the last one.
	}
}, MobileCRM.bridge.alert, null);
MobileCRM.UI.EntityForm.onChange(function (entityForm) {
	if (entityForm.context.changedItem == "StartTime") {
		var detailView = entityForm.getDetailView("General");
		var item = detailView.getItemByName("StartTime");
		MobileCRM.bridge.alert(item.value); // Show an alert with changed date&time
	}
}, MobileCRM.bridge.alert, null);
```