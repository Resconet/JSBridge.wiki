[v9.0] Binds or unbinds the handler for global event.

<p>This methods binds or unbinds a handler which is called when this or other iFrame raises the specified event by calling the <see cref="MobileCRM.Bridge.raiseGlobalEvent">MobileCRM.bridge.raiseGlobalEvent</see> method.</p><p>It can also bind a handler for pre-defined events EntityFormClosed, IFrameFormClosed, SyncStarted and SyncFinished.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**eventName** | **String** | Global event name.
**handler** | **function(args)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.

This example demonstrates how to register custom global event. Other iFrame can raise the event and provide the parameters. See <a href='#MobileCRM.Bridge.raiseGlobalEvent'>raiseGlobalEvent</a> for example of raising such an event.

```javascript
MobileCRM.bridge.onGlobalEvent("MyCustomEvent", function (args) {
	MobileCRM.bridge.alert("Retreived arguments from raised event 'MyCustomEvent' " + JSON.stringify(args));
}, true);
```
This example demonstrates how to use global event listener to handle the EntityFormClosed event for refreshing the product list on Order form after editing one of its product details.

```javascript
MobileCRM.bridge.onGlobalEvent("EntityFormClosed", function (closedEntityForm) {
	/// <param name='closedEntityForm' type='MobileCRM.UI.EntityForm'>An EntityForm object representing the form that was closed.</param>
	if (closedEntityForm.entity.entityName == "salesorderdetail")
		onProductChanged(closedEntityForm.entity.id);
}, true);
```