This example demonstrates how to set an "onChange" handler to perform the address field validation for editable rows on the entity list.

```javascript
MobileCRM.UI.EntityList.onChange(function (entityList) {
	/// <param name='entityList' type='MobileCRM.UI.EntityList'/>
	var context = entityList.context;
	if (context.propertyName == "address1_line1") {
		var editedEntities = entityList.context.entities;
		var props = editedEntities[0].properties;
		if (!props.address1_city)
			props.address1_city = "Boston";
	}
}, MobileCRM.bridge.alert, null);
```