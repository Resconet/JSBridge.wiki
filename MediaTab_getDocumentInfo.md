This example demonstrates how to get the document info from media tab.

```javascript
MobileCRM.UI.EntityForm.requestObject(
function (entityForm) {
	// get media tab by its name 
	var media = entityForm.getMediaTab("DocumentAction");
	media.getDocumentInfo(
		function (info) {
			// 0=None, 1=Signature, 2=WebPage, 3=Image, 4=File
			var documentInfo = JSON.stringify(info);
			MobileCRM.bridge.alert("Document info : \n\n" + documentInfo);
		},
		MobileCRM.bridge.alert
	);
},
MobileCRM.bridge.alert, null);
```