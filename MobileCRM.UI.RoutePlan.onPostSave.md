Binds or unbinds the handler for further actions on saved route.

<p>Bound handler is called with the RoutePlan object as an argument.</p><p>Use <see cref="MobileCRM.UI.RoutePlan.suspendPostSave">suspendPostSave</see> method to suspend the post-save process if an asynchronous operation is required.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function(RoutePlan)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.

This example demonstrates how to initiate the background synchronization if saved route contained a new visit ("Sync Login" option has to be turned off and "Save Password" turned on in Woodford configuration).

```javascript
var syncNeeded = false;
MobileCRM.UI.RoutePlan.onSave(function (routePlan) {
	if (!syncNeeded) {
		// Check if some of route entities isn't new
		syncNeeded = routePlan.myRoute.some(function (e) {
			return e.isNew;
		});
	}
}, true);
MobileCRM.UI.RoutePlan.onPostSave(function (routePlan) {
	if (syncNeeded) {
		syncNeeded = false;
		MobileCRM.Application.synchronize(true); // new item was saved - force background sync
	}
}, true);
```