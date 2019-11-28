This example demonstrates how to get specific culture information.

```javascript
MobileCRM.CultureInfo.load("en-GB", function (info) {
	///<param name='info' type='MobileCRM.CultureInfo' />
	var cultureInfo =
		"Display name: " + info.displayName + "\n" +
		"ISO name: " + info.ISOName + "\n" +
		"Native name: " + info.nativeName + "\n\n" +
		"Number format: " + JSON.stringify(info.numberFormat) + "\n\n" +
		"DateTime format: " + JSON.stringify(info.dateTimeFormat) + "\n" +
		"Right to left: " + info.isRightToLeft + "\n";

	// for further details about date, time and number format,
	// see MobileCRM.DateTimeFormat and MobileCRM.NumberFormat

	MobileCRM.bridge.alert(cultureInfo);
}, MobileCRM.bridge.alert, null);
```