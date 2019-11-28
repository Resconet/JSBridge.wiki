## Arguments

**Argument** | **Type** | Description
---|---|---
**entityName** | **String** | The logical name of the entity, e.g. "account".
**id** | **String** | GUID of the existing entity or null for new one.

This example demonstrates how to load the account entity with given id.

```javascript
// WARNING: async/await pattern requires ECMAScript 6 and it's not supported on Internet Explorer.
// It's supported by all modern browsers including mobile version of Chrome and Safari (requires Android 5+ and iOS 10+).
async function getAccountData(accountId) {
	try {
		var entity = await MobileCRM.DynamicEntity.loadAsync("account", accountId);
		MobileCRM.bridge.alert(JSON.stringify(entity));
	}
	catch (err) {
		MobileCRM.bridge.alert(err);
	}
}
```