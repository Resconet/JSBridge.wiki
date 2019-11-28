This example demonstrates how to remove an existing N-N relationship between competitor and product entities.

```javascript
var competitor = new MobileCRM.Reference("competitor", competitorid);
var product = new MobileCRM.Reference("product", productid);
MobileCRM.ManyToManyReference.remove("competitorproduct", competitor, product,
	function () { onRemoved(); },
	function (err) { showError(err); }
);
```