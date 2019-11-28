This example demonstrate how to asynchronously requests the IFrameForm object.

```javascript
function requestiFrame() {
	MobileCRM.UI.IFrameForm.requestObject(function (iFrame) {
		/// <param name='iFrame' type='MobileCRM.UI.IFrameForm'/>
		var p = document.createElement("p");
		p.innerText = "IFrameForm form properties = "
		for (var prop in iFrame.form) {
			p.innerText += prop + " : " + iFrame.form[prop];
		}
		document.appendChild(p);
	}, MobileCRM.bridge.alert, null);
}
```