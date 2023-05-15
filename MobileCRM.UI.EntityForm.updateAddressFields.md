Sets the address fields according to the current geo-location from platform-specific location service.

## Arguments

**Argument** | **Type** | Description
---|---|---
**latitude** | **Number** | The latitude from geo-location from platform-specific location service 
**longitude** | **Number** | longitude from geo-location from platform-specific location service

This example demonstrates how to obtain <see cref="MobileCRM.UI.EntityForm">MobileCRM.UI.EntityForm</see> object. Then use the <see cref="MobileCRM.Platform">MobileCRM.Platform</see> and getLocation method to receive latitude and longitude what update the address fields.

```javascript
MobileCRM.Platform.getLocation(function (res) {
	if (res.latitude && res.longitude) {
		MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
			entityForm.updateAddressFields(res.latitude, res.longitude);
		}, MobileCRM.bridge.alert);
	}
}, MobileCRM.bridge.alert);
```