[v9.1] Prints the document defined by file path.

## Arguments

**Argument** | **Type** | Description
---|---|---
**filePath** | **String** | A file path.
**landscape** | **Boolean** | True, to print the document in landscape. False, to print it in portrait
**errorCallback** | **function(errorMsg)** | The error callback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to print a file.

```javascript
function printFile(filePath) {
	/// <param name="filePath" type="String">A relative path to the file based on the application data root.</param>
	var service = new MobileCRM.Services.DocumentService();
	service.print(filePath, false, MobileCRM.bridge.alert, null);
}
```