This example demonstrates how to change the data source of a custom combo box item. Refer to <see cref="MobileCRM.UI.DetailViewItems.ComboBoxItem.">MobileCRM.UI.DetailViewItems.ComboBoxItem</see> object to see how to create a custom combo-box item.

```javascript
function updateCustomComboboxSource(name) {
	MobileCRM.UI.EntityForm.requestObject(
	function (entityForm) {
		/// <param name='entityForm' type='MobileCRM.UI.EntityForm'/>
		var detailView = entityForm.getDetailView("General");
		var itemIndex = detailView.getItemIndex(name);
		if (itemIndex >= 0)
			detailView.updateComboItemDataSource(itemIndex, { "New Option 1": "1", "New Option 2": "2" });
	}, true, null);
}
```