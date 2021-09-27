## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function(RoutePlan)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.

This example demonstrates how to initiate the background synchronization if a new visit was saved from route details ("Sync Login" option has to be turned off and "Save Password" turned on in Woodford configuration).

```javascript
var itemSyncNeeded = false;
MobileCRM.UI.RoutePlan.onItemSave(function (routePlan) {
	if (!itemSyncNeeded) {
		// Check if entity being saved isn't new
		itemSyncNeeded = routePlan.context.entityToSave.isNew;
	}
}, true);
MobileCRM.UI.RoutePlan.onItemPostSave(function (routePlan) {
	if (itemSyncNeeded) {
		itemSyncNeeded = false;
		MobileCRM.Application.synchronize(true); // new item was saved - force background sync
	}
}, true);
```