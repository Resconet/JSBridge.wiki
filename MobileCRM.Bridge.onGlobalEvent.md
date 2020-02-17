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
```Form.entity.entityName == "salesorderdetail")
		onProductChanged(closedEntityForm.entity.id);
}, true);
```