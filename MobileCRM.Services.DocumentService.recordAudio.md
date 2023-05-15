Asks the user to record an audio note and calls the async callback with file info.

## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(MobileCRM.Services.FileInfo)** | The callback function which is called asynchronously with <see cref="MobileCRM.Services.FileInfo">MobileCRM.Services.FileInfo</see> object as an argument.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to record an audio file (if platform supports this action).

```javascript
var service = new MobileCRM.Services.DocumentService();
service.recordAudio(function (fileInfo) {
	/// <param name='fileInfo' type='MobileCRM.Services.FileInfo '/>
	MobileCRM.bridge.alert("Audio file recorded: " + fileInfo.filePath + '\n' + fileInfo.url);
}, MobileCRM.bridge.alert);
```