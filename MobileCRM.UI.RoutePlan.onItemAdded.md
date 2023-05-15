Binds or unbinds the handler for &quot;Item Added&quot; event.

<p>Bound handler is called with the RoutePlan object as an argument.</p><p>The RoutePlan context object contains property &quot;entity&quot; carrying DynamicEntity object of the new visit record.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function(RoutePlan)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.

This example demonstrates how to modify new appointment when being included into the route.

```javascript
MobileCRM.UI.RoutePlan.onItemAdded(function (routePlan) {
	var newAppointment = routePlan.context.entity;
	newAppointment.properties.description = "Added from RoutePlan";
}, true);
```