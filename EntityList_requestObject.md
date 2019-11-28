This example demonstrates how to obtain and modify MobileCRM.UI.EntityList object. It selects the first list record and runs the first available button command on that record.

```javascript
MobileCRM.UI.EntityList.requestObject(function (entityList) {
	/// <param name='entityList' type='MobileCRM.UI.EntityList'>
	var listView = entityList.listView;
	// Select the first record.
	listView.selectedIndex = 0;
	// Take the first button (if any).
	var button = entityList.listButtons[0];
	if (button){
		MobileCRM.bridge.alert("button '" + button + "' was clicked.")
		MobileCRM.UI.EntityList.runCommand(button); // Run its command.
	}
}, MobileCRM.bridge.alert, null);
```