This example demonstrates how to get device info <see cref="MobileCRM._DeviceInfo">MobileCRM._DeviceInfo</see> object.

```javascript
// Request device info object
MobileCRM.Platform.getDeviceInfo(
	function (info) {
		/// <param name="info" type="MobileCRM._DeviceInfo"></param>
		var result = "Device Info : \n";
		for (var prop in info) {
			result += prop + " : " + info[prop].toString(); +  "\n";
		}
		MobileCRM.bridge.alert(result);
	},
	MobileCRM.bridge.alert
);
```