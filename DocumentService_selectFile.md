This example demonstrates how select a file.

```javascript
var service = new MobileCRM.Services.DocumentService();
service.allowChooseVideo = true;
service.selectFile(
	function (fileInfo) {
		/// <param name='fileInfo' type='MobileCRM.Services.FileInfo '/>
		MobileCRM.bridge.alert("File pasted: " + fileInfo.filePath + '\n' + fileInfo.url);
	},
	MobileCRM.bridge.alert
);
```