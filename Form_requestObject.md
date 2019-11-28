This example demonstrates how to request <see cref="MobileCRM.Configuration">MobileCRM.UI.Form</see> object and change caption and maximize.

```javascript
MobileCRM.UI.Form.requestObject(
	function (form) {
		/// <param name='form' type='MobileCRM.UI.Form'/>
		form.caption = "Custom caption";
		if (form.canMaximize)
			form.isMaximized = true;
	},
	MobileCRM.bridge.alert
);
```