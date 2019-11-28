This example demonstrates how to register the event handler on the detail link item.

```javascript
function registerEvent(itemName){
	MobileCRM.UI.EntityForm.requestObject(
	function (entityForm) {
		var detailView = entityForm.getDetailView("General");
		var linkItem = detailView.getItemByName(itemName);
		if (linkItem) {
			// The item was already inserted on the form.
			// Just set the value property and bind the handler.
			linkItem.setTypedValue("value", "System.String", itemName); // The type must be set explicitly for LinkItem
			detailView.registerClickHandler(linkItem, onLinkItemClick);
		}
		else {
			// create MobileCRM.UI.DetailViewItems.LinkItem
			linkItem = new MobileCRM.UI.DetailViewItems.LinkItem("SaveLink", itemName);
			detailView.registerClickHandler(linkItem, onLinkItemClick);
			detailView.insertItem(linkItem, -1); // Place the item as the last one.
		}
	},
	MobileCRM.bridge.alert
);
}
function onLinkItemClick(itemName, detailViewName) {
	/// <param name="itemName" type="String">The name of detail view item which has been clicked.</params>
	/// <param name="detailViewName" type="String">The name of detail view which contains the clicked item.</params>
	MobileCRM.UI.EntityForm.saveAndClose();
}
```