This example demonstrates how to fetch a list of accounts and process their names using XML fetch query.

```javascript
var xmlData = '<fetch resultformat="Array"><entity name="account"><attribute name="accountid"/>' +
	'<attribute name="name"/></entity></fetch>';
MobileCRM.FetchXml.Fetch.executeFromXML(
	xmlData,
		function (result) {
			for (var i in result) {
				var props = result[i];
				processAccount(props[0], props[1]);
			}
		},
	function (err) {
		MobileCRM.bridge.alert("Error fetching accounts: " + err);
	},
	null
);
```