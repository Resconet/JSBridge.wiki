This example demonstrates how to control the visibility of the custom command "Scanner". It can be used for any product entity having the field "productnumber" empty. The custom command can be added onto the form via Woodford or Resco CRM.

```javascript
MobileCRM.UI.EntityForm.onCanExecuteCommand("custom_Scanner", function (entityForm) {
	var entity = entityForm.entity;
	return !entity.properties["productnumber"];
}, true);
```ity
	function (entityForm) {
		return false;
	},
	true
);
```