This example demonstrates how to create a new N-N relationship between competitor and product entities.

```javascript
var competitor = new MobileCRM.Reference("competitor", competitorid);
var product = new MobileCRM.Reference("product", productid);
MobileCRM.ManyToManyReference.create("competitorproduct", competitor, product,
	function () { onCreated(); },
	function (err) { showError(err); }
);
```