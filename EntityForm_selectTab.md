This example demonstrates how to select the associated contacts tab on the account entity form.

```javascript
MobileCRM.UI.EntityForm.requestObject(
	function (entityForm) {
		entityForm.selectTab(
			// The name of the associated contacts tab consists of the entity logical name, 
			// the lookup field name and the source entity name.
			"contact.parentcustomerid.account",
			MobileCRM.bridge.alert
		);
	},
	MobileCRM.bridge.alert,
	null
);
```