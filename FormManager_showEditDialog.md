This example demonstrates how to open active account detail form.

```javascript
function openAccountEditDetail() {
	var account = new MobileCRM.FetchXml.Entity("account");
	account.addAttribute("accountid");
	// only active record can have edit form
	account.filter = new MobileCRM.FetchXml.Filter();
	account.filter.where("statecode", "eq", "0");
	// only one record will be fetched
	var fetch = new MobileCRM.FetchXml.Fetch(account, 1);
	fetch.execute(
		"Array",  // Take the results as an array of arrays with field values
		function (res) {
			MobileCRM.UI.FormManager.showEditDialog("account", res[0][0], null);
		},
		MobileCRM.bridge.alert
	);
}
```