This example demonstrate how to show a new iFrame form. Method must be called from another iFrame with some options.

```javascript
function show() {
	MobileCRM.UI.IFrameForm.requestObject(function (iFrame) {
		/// <param name='iFrame' type='MobileCRM.UI.IFrameForm'/>
		MobileCRM.UI.IFrameForm.show("TestIframe", "http://www.google.com/", false, options = { text: "Some Text as option." });
	}, MobileCRM.bridge.alert, null);
}
```