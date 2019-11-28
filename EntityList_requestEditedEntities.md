This example demonstrates how to obtain the list of entities edited on the entity list.

```javascript
MobileCRM.UI.EntityList.requestEditedEntities(function (editedEntities) {
	/// <param name='editedEntities' type='Array'>Array of edited DynamicEntities.<param/>
	var editedEntitiesRecord = [];
	for (var i in editedEntities) {
		editedEntitiesRecord.push(editedEntities[i]);
	}
	MobileCRM.bridge.alert("Edited entities : " + editedEntitiesRecord.toString());
}, MobileCRM.bridge.alert, null);
```