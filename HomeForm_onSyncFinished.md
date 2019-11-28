This example demonstrates how to handle the synchronization finished event from the home form replacement iFrame.

```javascript
MobileCRM.UI.HomeForm.onSyncFinished(
	function (homeForm) {
		/// <param name="homeForm" type="MobileCRM.UI.HomeForm"/>
		if (homeForm.lastSyncResult.newCustomizationReady && !homeForm.lastSyncResult.customizationDownloaded) {
			MobileCRM.bridge.alert("Application update is available");
		}
	},
	null
);
```