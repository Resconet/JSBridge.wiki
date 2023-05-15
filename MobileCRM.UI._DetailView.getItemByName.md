Returns the <see cref="MobileCRM.UI._DetailItem">MobileCRM.UI._DetailItem</see> with specified name or "null".

## Arguments

**Argument** | **Type** | Description
---|---|---
**name** | **String** | A name of requested detail item.

This example demonstrates how to get specific detail item object. In our case it takes the one with name "SaveLink"

```javascript
MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
	/// <param name='entityForm' type='MobileCRM.UI.EntityForm'/>
	var detailView = entityForm.getDetailView("General");
	var linkItem = detailView.getItemByName("SaveLink");
	// ...
}, MobileCRM.bridge.alert, null);
```