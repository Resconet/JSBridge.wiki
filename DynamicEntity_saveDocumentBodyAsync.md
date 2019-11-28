This example demonstrates how to save the document body (e.g. attached image) for newly created annotation (Note). Following function locally stores the attachment (defined by file path) for newly created note.

```javascript
// WARNING: async/await pattern requires ECMAScript 6 and it's not supported on Internet Explorer.
// It's supported by all modern browsers including mobile version of Chrome and Safari (requires Android 5+ and iOS 10+).
async function saveAnnotation(filePath, accountReference) {
	///<param name='filePath' type='String'>path to file for annotation attachment.</param>
	///<param name='accountReference' type='MobileCRM.Reference'>Reference to account.</param>
	try{
		var relationship = new MobileCRM.Relationship("objectid", accountReference);
		var annotation = await MobileCRM.DynamicEntity.saveDocumentBody(null, null, relationship, filePath, null);
		MobileCRM.bridge.alert(annotation.entityName + " '" + annotation.primaryName + "' successfully saved.");
	}
	catch (error) {
		MobileCRM.bridge.alert("An error occurred: " + error);
	}
}
```