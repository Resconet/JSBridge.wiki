This example demonstrates how to get the window "width" and "height".

```javascript
MobileCRM.bridge.getWindowSize(
	function (obj) {
		MobileCRM.bridge.alert("window size : " + obj.width + " x " + obj.height);
	},
	MobileCRM.bridge.alert
);
```