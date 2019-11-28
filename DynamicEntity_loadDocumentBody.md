This example demonstrates how to load the document body (e.g. attached image) for given annotation (Note). Following function loads locally stored attachment for note defined by its id and sets the base-64 data as image source.

```javascript
function loadAccountDocumentBody(accountid){
	MobileCRM.DynamicEntity.loadDocumentBody("annotation", accountidid, function (base64str) {
		/// <param name='base64str' type='String'>parameter contains a string with base64-encoded attachment data.</param>
		MobileCRM.bridge.alert("Base64String: \n\n" + base64str);
		var imgElement = document.getElementById("img-result");
		if (imgElement)
			imgElement.setAttribute("src", "data:image/jpeg;base64," + base64str); // set the "src" attribute for out <img> element
	}, MobileCRM.bridge.alert, null);
}
```