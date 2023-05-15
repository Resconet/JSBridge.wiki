Gets the device information.

## Arguments

**Argument** | **Type** | Description
---|---|---
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> will carry a <see cref="MobileCRM._DeviceInfo">MobileCRM._DeviceInfo</see> object.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.

This example demonstrates how to get device info <see cref="MobileCRM._DeviceInfo">MobileCRM._DeviceInfo</see> object.

```javascript
// Request device info object
MobileCRM.Platform.getDeviceInfo(function (info) {
	/// <param name="info" type="MobileCRM._DeviceInfo"></param>
	var result = "Device Info : \n";
	for (var prop in info) {
		result += prop + " : " + info[prop].toString();
		+"\n";
	}
	MobileCRM.bridge.alert(result);
}, MobileCRM.bridge.alert);
```