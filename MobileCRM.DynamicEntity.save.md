## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(err)** | A callback function for asynchronous result. The <b>err</b> argument will carry the error message or null in case of success. The callback is called in scope of DynamicEntity object which is being saved.
**forceMode** | **Boolean** | [v10.0.2] Optional parameter which forces online/offline mode for saving. Set &quot;true&quot; to save entity online; &quot;false&quot; to save it offline. Any other value (including &quot;undefined&quot;) causes entity tobe saved in currently selected application offline/online mode.

This example demonstrates how to modify an existing account. It updates the GPS coordinates for given account.

```javascript
function updateGPS(accountid, latitude, longitude) {
	var account = new MobileCRM.DynamicEntity("account", accountid);
	var props = account.properties;
	props.address1_latitude = latitude;
	props.address1_longitude = longitude;
	account.save(function (error) {
		if (error)
			MobileCRM.bridge.alert("An error occurred: " + error);
		else {
			// callback is called in scope of newly created MobileCRM.DynamicEntity object; thus we can access the data using "this" keyword
			logModification(this.id, this.primaryName);
		}
	});
}
```