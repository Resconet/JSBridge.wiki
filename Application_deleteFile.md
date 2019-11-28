This example demonstrates how to delete an application storage file.

```javascript
MobileCRM.Application.deleteFile("TestData/MyFile.txt", function (res) {
	MobileCRM.bridge.alert("File was deleted");
}, function () {
	MobileCRM.bridge.alert("File wasn't deleted");
});
```