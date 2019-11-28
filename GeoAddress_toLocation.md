This example demonstrates how to translate civic address into the GPS position.

```javascript
var addr = new MobileCRM.Services.GeoAddress();
addr.country = "UK";
addr.city = "London";
addr.street = "Downing Street";
addr.streetNumber = "10";
addr.toLocation(function (location) {
	// location is {latitude: 51.50344025, longitude: -0.127708109585621}
	MobileCRM.bridge.alert(location.latitude + "\n" + location.longitude);
}, MobileCRM.bridge.alert, null);
```