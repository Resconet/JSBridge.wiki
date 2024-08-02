Asks the user to choose a media (image, video, depending on the value of allowChooseVideo property) and calls the async callback with file info.

## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(MobileCRM.Services.FileInfo)** | The callback function which is called asynchronously with <see cref="MobileCRM.Services.FileInfo">MobileCRM.Services.FileInfo</see> object as an argument.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to select a photo.

```javascript
var service = new MobileCRM.Services.DocumentService();
service.selectPhoto(function (fileInfo) {
	/// <param name='fileInfo' type='MobileCRM.Services.FileInfo '/>
	MobileCRM.bridge.alert("File pasted: " + fileInfo.filePath + "\n" + fileInfo.url);
	document.getElementById("imgElement").src = fileInfo.url;
}, MobileCRM.bridge.alert);
```