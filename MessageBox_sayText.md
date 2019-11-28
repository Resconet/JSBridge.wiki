This example demonstrates how to display simple popup with multi-line text.

```javascript
var text = "Thank you for using this method\nPress OK to continue."
MobileCRM.UI.MessageBox.sayText(text, function () {
	// ... continue execution
});
```