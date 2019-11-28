This example demonstrates how to modify an existing account. It updates the GPS coordinates for given account.

```javascript
function updateGPS(accountid, latitude, longitude) {
	var account = new MobileCRM.DynamicEntity("account", accountid);
	var props = account.properties;
	props.address1_latitude = latitude;
	props.address1_longitude = longitude;
	account.save(
		function (error) {
			if (error)
				MobileCRM.bridge.alert("An error occurred: " + error);
			else {
				// callback is called in scope of newly created MobileCRM.DynamicEntity object; thus we can access the data using "this" keyword
				logModification(this.id, this.primaryName);
			}
		}
	);
}
```