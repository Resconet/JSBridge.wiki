This example demonstrates how to create a mobile report document of specific format.

```javascript
function fetchReportXML() {
	var report = new MobileCRM.FetchXml.Entity("resco_mobilereport");
	report.addAttribute("resco_data");

	var fetch = new MobileCRM.FetchXml.Fetch(report);
	fetch.execute("Array", function (res) {
		/// <param name='res' type='Array'>Array of results carrying resco_data field value.</param>
		if (res.length > 0) {
			var reportXML = res[0][0];
			runMobileReport(reportXML);
		}
	}, MobileCRM.bridge.alert, null);
}
// Alternatively, you can run your own custom mobile report definition.
// Assumes that 'salesorder' entity have 'totalamount' and 'name' attributes enabled.
function runMobileReport(reportXML) {
	var fetchXML = "<fetch version='1.0' count='1' resultformat='Array' mapping='logical' distinct='true'><entity name='salesorder'><attribute name='discountamount' /><attribute name='totalamount' /><attribute name='name' /></entity></fetch>";

	MobileCRM.Configuration.requestObject(function (config) {
		/// <param name='config' type='MobileCRM.Configuration'/>
		var filePath = config.storageDirectory + "/MyCustomReport.pdf";	 // Create file in storage directory.
		MobileCRM.MobileReport.runReport(fetchXML, reportXML, "Pdf", null, false, filePath, function (res) {
			/// in success callback, report form with data and fetch should be displayed.
		}, MobileCRM.bride.alert);
	}, MobileCRM.bridge.alert, null);
}
```