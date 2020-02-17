## Arguments

**Argument** | **Type** | Description
---|---|---
**command** | **String** | The name of the EntityForm command. Optionally can contain the param value separated by slash (e.g. ChangeStatus/5).
**handler** | **function(entityForm)** | The handler function that has to be bound or unbound. Handler&#39;s return value indicates whether the command is enabled (true/false).
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.

This example demonstrates how to control the visibility of the custom command "Scanner". It can be used for any product entity having the field "productnumber" empty. The custom command can be added onto the form via Woodford or Resco CRM.

```javascript
MobileCRM.UI.EntityForm.onCanExecuteCommand("custom_Scanner", function (entityForm) {
	var entity = entityForm.entity;
	return !entity.properties["productnumber"];
}, true);
```
function (entityForm) {
	return false;
}, true);
```