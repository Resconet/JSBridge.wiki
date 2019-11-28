This example demonstrates how to record a video (if platform supports this action).

```javascript
var service = new MobileCRM.Services.DocumentService();
service.recordVideo(
	function (fileInfo) {
		/// <param name='fileInfo' type='MobileCRM.Services.FileInfo '/>
		MobileCRM.bridge.alert("Video file recorded: " + fileInfo.filePath + '\n' + fileInfo.url);
	},
	MobileCRM.bridge.alert
);
```