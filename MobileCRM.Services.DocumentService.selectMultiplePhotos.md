## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(MobileCRM.Services.FileInfo)** | The callback function which is called asynchronously with <see cref="MobileCRM.Services.FileInfo">MobileCRM.Services.FileInfo</see> object as an argument.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how enumerate through multiple photos using **nextInfo** iterator.

```javascript
function selectMultiplePhotos() {
	var service = new MobileCRM.Services.DocumentService();
	service.selectMultiplePhotos(function (fileInfo) {
		var filePaths = [];
		while (fileInfo) {
			filePaths.push(fileInfo.filePath);
			fileInfo = fileInfo.nextInfo;
		}
		MobileCRM.bridge.alert(JSON.stringify(filePaths));
	}, MobileCRM.bridge.alert, null);
}
```