This example demonstrates how to change the Home Form title.

```javascript
function changeTitle(newTitle) {
	MobileCRM.UI.HomeForm.requestObject(
		function (homeForm) {
			/// <param name="homeForm" type="MobileCRM.UI.HomeForm"/>
			homeForm.form.caption = "My Changed Caption";
			return true;
		},
		MobileCRM.bridge.alert
	);
}
```