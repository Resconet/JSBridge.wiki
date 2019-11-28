This example demonstrates how to delete an application storage folder.

```javascript
MobileCRM.Application.deleteDirectory("TestData/MyFolder", function (res) {
	MobileCRM.bridge.alert("Folder was deleted");
}, function () {
	MobileCRM.bridge.alert("Folder wasn't deleted");
});
```