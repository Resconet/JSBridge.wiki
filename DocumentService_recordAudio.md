This example demonstrates how to record an audio file (if platform supports this action).

```javascript
var service = new MobileCRM.Services.DocumentService();
service.recordAudio(
	function (fileInfo) {
		/// <param name='fileInfo' type='MobileCRM.Services.FileInfo '/>
		MobileCRM.bridge.alert("Audio file recorded: " + fileInfo.filePath + '\n' + fileInfo.url);
	},
	MobileCRM.bridge.alert
);
```