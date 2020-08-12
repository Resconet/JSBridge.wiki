## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(platform)** | The callback function that is called asynchronously with serialized Platform object as argument.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to get <see cref="MobileCRM.Platform">MobileCRM.Platform</see> object.

```javascript
		// Request MobileCRM.Platform object
		MobileCRM.Platform.requestObject(function (platform) {
			/// <param name="platform" type="MobileCRM.Platform"></param>
			var result = "Platform Info : \n";
			for (var prop in platform) {
				result += prop + " : " + platform[prop] + "\n";
			}
			MobileCRM.bridge.alert(result);
		}, MobileCRM.bridge.alert);
```