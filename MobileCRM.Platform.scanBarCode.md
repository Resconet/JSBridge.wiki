## Arguments

**Argument** | **Type** | Description
---|---|---
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> will carry an array of strings with scanned codes.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.

This example demonstrates how to call Barcode scanner and get the barcode.

```javascript
		MobileCRM.Platform.scanBarCode(function (barcodes) {
			/// <param name="barcode" type="Array">Array of scanned barcode</param>
			barcode = "";
			for (var i in barcodes)
				barcode += "\n barcode " + i + " : " + barcodes[i];
			MobileCRM.bridge.alert(barcode);
		}, MobileCRM.bridge.alert);
```