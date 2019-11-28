This example demonstrates how to execute command defined by its name. This function executes the default 'Qualify' command on the Lead entity edit form.

```javascript
function onQualifyLead() {
	MobileCRM.UI.EntityForm.executeCommandByName(
		"Qualify",
		function (entityForm) {
			/// <param name='entityForm' type='MobileCRM.UI.EntityForm'/>
		},
		MobileCRM.bridge.alert
	);
}
```