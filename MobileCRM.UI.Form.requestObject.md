[v8.0] Requests the currently opened Form object.

Method initiates an asynchronous request which either ends with calling the <b>errorCallback</b> or with calling the <b>callback</b> with Javascript version of Form object. See <see cref="MobileCRM.Bridge.requestObject">MobileCRM.Bridge.requestObject</see> for further details.

## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(form)** | The callback function that is called asynchronously with serialized Form object as argument. Callback should return true to apply changed properties.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to request <see cref="MobileCRM.Configuration">MobileCRM.UI.Form</see> object and change caption and maximize.

```javascript
MobileCRM.UI.Form.requestObject(function (form) {
	/// <param name='form' type='MobileCRM.UI.Form'/>
	form.caption = "Custom caption";
	if (form.canMaximize)
		form.isMaximized = true;
}, MobileCRM.bridge.alert);
```