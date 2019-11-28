[Obsolete]This example demonstrates how to create or remove N-N relationship between contact and account entities.

```javascript
var competitor = new MobileCRM.Reference("competitor", competitorid);
var product = new MobileCRM.Reference("product", productid);
MobileCRM.ManyToManyReference.addRecord("competitorproduct", competitor, product,
	function () { onCreated(); },
	function (err) { showError(err); }
);
```