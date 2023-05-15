[v10.0] Binds or unbinds the handler for onSave event on EntityList.

Bound handler is called with the EntityList object as an argument. The EntityList context object contains &quot;entities&quot; property with the list of all changed entities and property &quot;errorMessage&quot; that can be used to cancel save with an error.

## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function(entityList)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.

This example demonstrates how to set an "onSave" handler to perform a validation before saving entities edited on the entity list. It will cancel the save process and sets the error message if the fax value is shorter than 4 characters.

```javascript
MobileCRM.UI.EntityList.onSave(function (entityList) {
	/// <param name='entityList' type='MobileCRM.UI.EntityList'/>
	var editedEntities = entityList.context.entities;
	var saveHandler = entityList.suspendSave();
	for (var i in editedEntities) {
		var entity = editedEntities[i];
		if (entity.properties.fax.length < 3) {
			saveHandler.resumeSave("record : " + entity.primaryName + " has short fax");
			return;
		}
	}
	saveHandler.resumeSave();
}, MobileCRM.bridge.alert, null);
```