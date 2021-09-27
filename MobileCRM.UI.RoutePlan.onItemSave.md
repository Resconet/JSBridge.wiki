## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function(RoutePlan)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.

This example demonstrates how to perform asynchronous route entitiy save validation when saving visit from the route details.

```javascript
var handler = routePlan.suspendSave();
MobileCRM.UI.RoutePlan.onItemSave(function (routePlan) {
	var entityToSave = routePlan.context.entityToSave;
	// Perform additional asynchronous validation on entities that are about to be saved.
	checkParentAccountAsync(entityToSave, function (errorMessage) {
		if (errorMessage)
			handler.resumeSave("Can't save the route: " + errorMessage);
		else
			handler.resumeSave();
	});
});
```