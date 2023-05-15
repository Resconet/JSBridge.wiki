Asks the user to record an video and calls the async callback with file info.

## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(MobileCRM.Services.FileInfo)** | The callback function which is called asynchronously with <see cref="MobileCRM.Services.FileInfo">MobileCRM.Services.FileInfo</see> object as an argument.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to record a video (if platform supports this action).

```javascript
var service = new MobileCRM.Services.DocumentService();
service.recordQuality = "Medium";
service.recordVideo(function (fileInfo) {
	/// <param name='fileInfo' type='MobileCRM.Services.FileInfo '/>
	MobileCRM.bridge.alert("Video file recorded: " + fileInfo.filePath + '\n' + fileInfo.url);
}, MobileCRM.bridge.alert);
```