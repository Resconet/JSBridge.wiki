[v9.0] Asynchronously requests the IFrameForm object.

Method initiates an asynchronous request which either ends with calling the <b>errorCallback</b> or with calling the <b>callback</b> with Javascript version of IFrameForm object. See <see cref="MobileCRM.Bridge.requestObject">MobileCRM.Bridge.requestObject</see> for further details.

## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(iFrameForm)** | The callback function that is called asynchronously with serialized <see cref="MobileCRM.UI.IFrameForm">MobileCRM.UI.IFrameForm</see> object as argument. Callback should return true to apply changed properties.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrate how to asynchronously requests the IFrameForm object.

```javascript
function requestiFrame() {
	MobileCRM.UI.IFrameForm.requestObject(function (iFrame) {
		/// <param name='iFrame' type='MobileCRM.UI.IFrameForm'/>
		var p = document.createElement("p");
		p.innerText = "IFrameForm form properties = ";
		for (var prop in iFrame.form) {
			p.innerText += prop + " : " + iFrame.form[prop];
		}
		document.appendChild(p);
	}, MobileCRM.bridge.alert, null);
}
```