This example demonstrates how to delete an account with given id.

```javascript
MobileCRM.DynamicEntity.deleteById(
	"account",
	accountid,
	function () {
		onAccountDeleted(accountid);
	},
	function (error) {
		MobileCRM.bridge.alert("An error occurred: " + error);
	}
);
```