This example demonstrates how to display the parent account form by pressing the custom contact list button 'OpenAccount'. The custom command can be added on the view via Woodford/Resco CRM.

```javascript
MobileCRM.UI.EntityList.onCommand("custom_OpenAccount", function (entityList) {
	/// <param name='entityList' type='MobileCRM.UI.EntityList'>
	var customer = entityList.selectedEntity;
	if (customer != undefined) {
		MobileCRM.UI.FormManager.showDetailDialog(customer.entityName, customer.id);
	}
}, true, null);
```