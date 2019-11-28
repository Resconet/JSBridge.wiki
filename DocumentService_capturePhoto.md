This example demonstrates how to capture the photo and place it into &lt;img&gt; element.

```javascript
var service = new MobileCRM.Services.DocumentService();
service.maxImageSize = "640x480"; // maxImageSize can have one of following values: "Default", "640x480", "1024x768", "1600x1200", "2048x1536", "2592x1936"
service.capturePhoto(
	function (fileInfo) {
		/// <param name='fileInfo' type='MobileCRM.Services.FileInfo '/>
		if (fileInfo.url)
			testImg.src = fileInfo.url;
	},
	MobileCRM.bridge.alert
);
```