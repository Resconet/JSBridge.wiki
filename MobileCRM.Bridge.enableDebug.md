Enables platform-specific features for debugging the web page.

<p>After calling this method, it is possible to attach the Google Chrome debugger into the web page opened in MobileCRM application running on Android (KitKat or newer).</p><p>This method also activates the Javascript warnings in Windows 7 app.</p><p>It has dummy implementation on iOS and Android debug build.</p>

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