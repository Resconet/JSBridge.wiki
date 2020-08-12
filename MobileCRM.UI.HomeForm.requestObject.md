## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(homeForm)** | The callback function that is called asynchronously with serialized HomeForm object as argument. Callback should return true to apply changed properties.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to change the Home Form title.

```javascript
		function changeTitle(newTitle) {
			MobileCRM.UI.HomeForm.requestObject(function (homeForm) {
				/// <param name="homeForm" type="MobileCRM.UI.HomeForm"/>
				homeForm.form.caption = "My Changed Caption";
				return true;
			}, MobileCRM.bridge.alert);
		}
```