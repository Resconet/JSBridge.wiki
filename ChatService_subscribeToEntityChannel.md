This example demonstrates how subscribe current chat user to an entity channel.

```javascript
function joinChannel(entityRef) {
	/// <param name="entityRef" type="MobileCRM.Reference">
	/// Reference to an entity whose channel we want to join.
	/// </param>
	MobileCRM.Services.ChatService.getService(function (service) {
		service.subscribeToEntityChannel(entityRef, true, function () {
			MobileCRM.UI.MessageBox.sayText("You've joined the channel " + entityRef.primaryName);
		}, MobileCRM.bridge.alert);
	}, MobileCRM.bridge.alert);
}
```