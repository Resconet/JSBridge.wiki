[v9.2] Starts editing the detail item and sets the focus on it.

## Arguments

**Argument** | **Type** | Description
---|---|---
**index** | **Number** | Selected item index.

This example demonstrates how to focus specific item (with index 1) and initiate its editing.

```javascript
MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
	/// <param name='entityForm' type='MobileCRM.UI.EntityForm'/>
	var detailView = entityForm.getDetailView("General");
	detailView.startEditItem(1);
}, MobileCRM.bridge.alert, null);
```