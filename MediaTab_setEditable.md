This example demonstrates how to set the media tab editable or read-only.

```javascript
MobileCRM.UI.EntityForm.requestObject(
	function (entityForm) {
		// get media tab by its name 
		var media = entityForm.getMediaTab("DocumentAction");
		media.setEditable(true, MobileCRM.bridge.alert); // set false to make it read-only
	},
	MobileCRM.bridge.alert, null
);
```