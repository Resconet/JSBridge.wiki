Binds or unbinds the handler for &quot;Item Completed&quot; event.

<p>Bound handler is called with the RoutePlan object as an argument.</p><p>The RoutePlan context object contains property &quot;entity&quot; carrying DynamicEntity object af completed visit record being removed from route plan.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function(RoutePlan)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.
