This example demonstrates how to call Barcode scanner and get the barcode.

```javascript
MobileCRM.Platform.scanBarCode(
	function (barcodes) {
		/// <param name="barcode" type="Array">Array of scanned barcode</param>
		barcode = "";
		for (var i in barcodes)
			barcode += "\n barcode " + i + " : " + barcodes[i];
		MobileCRM.bridge.alert(barcode);
	},
	MobileCRM.bridge.alert
);
```