This example demonstrates how to save the document body (e.g. attached image) for newly created annotation (Note). Following function locally stores the attachment (defined by file path) for newly created note.

```javascript
function saveAnnotation(filePath, accountReference) {
	///<param name='filePath' type='String'>path to file for annotation attachment.</param>
	///<param name='accountReference' type='MobileCRM.Reference'>Reference to account.</param>
	var relationship = new MobileCRM.Relationship("objectid", accountReference);
	MobileCRM.DynamicEntity.saveDocumentBody(null, null, relationship, filePath, null, function (annotation) {
		///<param name='annotation' type='MobileCRM.Reference'>Reference to nelwy created annotation.</param>
		MobileCRM.bridge.alert(annotation.entityName + " '" + annotation.primaryName + "' successfully saved.");
	}, MobileCRM.bridge.alert, null);
}
```