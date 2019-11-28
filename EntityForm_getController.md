This example demonstrates how to get the controller on edit form by its view name.

```javascript
function getController() {
	MobileCRM.UI.EntityForm.requestObject(
		function (entityForm) {
			/// <param name='entityForm' type='MobileCRM.UI.EntityForm'/>
			var iframeController = entityForm.getController("iFrame");
		},
		MobileCRM.bridge.alert
	);
}
```