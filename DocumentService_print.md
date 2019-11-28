This example demonstrates how to print a file.

```javascript
function printFile(filePath) {
	/// <param name="filePath" type="String">A relative path to the file based on the application data root.</param>
	var service = new MobileCRM.Services.DocumentService();
	service.print(filePath, false, MobileCRM.bridge.alert, null);
}
```