Requests the EntityList object.

Method initiates an asynchronous request which either ends with calling the <b>errorCallback</b> or with calling the <b>callback</b> with Javascript version of EntityList object. See <see cref="MobileCRM.Bridge.requestObject">MobileCRM.Bridge.requestObject</see> for further details.

## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(entityList)** | The callback function that is called asynchronously with serialized EntityList object as argument See <see cref="MobileCRM.UI.EntityList">MobileCRM.UI.EntityList</see> for further details.</remarks>. Callback should return true to apply changed properties.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to obtain and modify MobileCRM.UI.EntityList object. It selects the first list record and runs the first available button command on that record.

```javascript
MobileCRM.UI.EntityList.requestObject(function (entityList) {
	/// <param name='entityList' type='MobileCRM.UI.EntityList'>
	var listView = entityList.listView;
	// Select the first record.
	listView.selectedIndex = 0;
	// Take the first button (if any).
	var button = entityList.listButtons[0];
	if (button) {
		MobileCRM.bridge.alert("button '" + button + "' was clicked.");
		MobileCRM.UI.EntityList.runCommand(button); // Run its command.
	}
}, MobileCRM.bridge.alert, null);
```