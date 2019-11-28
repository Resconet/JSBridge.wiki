This example demonstrates how to select a photo.

```javascript
var service = new MobileCRM.Services.DocumentService();
service.selectPhoto(
	function (fileInfo) {
		/// <param name='fileInfo' type='MobileCRM.Services.FileInfo '/>
		MobileCRM.bridge.alert("File pasted: " + fileInfo.filePath + '\n' + fileInfo.url);
		document.getElementById("imgElement").src = fileInfo.url;
	},
	MobileCRM.bridge.alert
);
```