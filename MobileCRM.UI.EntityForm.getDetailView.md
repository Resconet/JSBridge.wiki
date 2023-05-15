Returns the DetailView by its name.

## Arguments

**Argument** | **Type** | Description
---|---|---
**name** | **String** | A name of DetailView.

This example demonstrates how to get the DetailView on edit form by its name.

```javascript
function getController() {
	MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
		/// <param name='entityForm' type='MobileCRM.UI.EntityForm'/>
		var generalView = entityForm.getDetailView("General");
	}, MobileCRM.bridge.alert);
}
```