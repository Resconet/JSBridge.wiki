## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function(RoutePlan)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.

This example demonstrates how to validate the route entities before saving.

```javascript
MobileCRM.UI.RoutePlan.onSave(function (routePlan) {
	var visitEntities = routePlan.myRoute;
	visitEntities.forEach(function (appointment) {
		if (appointment.isNew && appointment.properties.scheduledon < new Date()) {
			routePlan.context.errorMessage = "Visits can't be planned to past.";
		}
	});
}, true, null);
```
This example demonstrates how to perform asynchronous route entities save validation.

```javascript
MobileCRM.UI.RoutePlan.onSave(function (routePlan) {
	var handler = routePlan.suspendSave();
	var dirtyEntities = routePlan.myRoute.filter(function (appointment) {
		return appointment.isDirty;
	});
	// Perform additional asynchronous validation on entities that are about to be saved.
	checkParentAccountAsync(dirtyEntities, function (errorMessage) {
		if (errorMessage)
			handler.resumeSave("Can't save the route: " + errorMessage);
		else
			handler.resumeSave();
	});
}, true, null);
```