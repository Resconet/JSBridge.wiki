This example demonstrates how to create a folder in the application storage.

```javascript
MobileCRM.Application.createDirectory("TestData/MyFolder", function () {
	MobileCRM.bridge.alert("Folder was created");
}, function () {
	MobileCRM.bridge.alert("Folder wasn't created");
});
```