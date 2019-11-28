## Arguments

**Argument** | **Type** | Description
---|---|---
**text** | **String** | A text to be shown.

This example demonstrates how to display simple popup with multi-line text.

```javascript
// WARNING: async/await pattern requires ECMAScript 6 and it's not supported on Internet Explorer.
// It's supported by all modern browsers including mobile version of Chrome and Safari (requires Android 5+ and iOS 10+).
var text = "Thank you for using this method\nPress OK to continue."
await MobileCRM.UI.MessageBox.sayText(text);
// ... execution continues after user closes the message box
```