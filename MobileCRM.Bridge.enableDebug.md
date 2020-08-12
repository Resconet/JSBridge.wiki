## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(obj)** | The callback function that is called asynchronously.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called asynchronously in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to switch the Android WebView into debugging mode which enables remote connection from Google Chrome device inspector.

```javascript
		MobileCRM.bridge.enableDebug();
```