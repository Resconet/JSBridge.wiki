## Arguments

**Argument** | **Type** | Description
---|---|---
**viewName** | **String** | The name of the entity view which has to be selected.

This example demonstrates how to retrieve views for entity and select first different view on the entity list.

```javascript
		MobileCRM.UI.EntityList.requestObject(function (entityList) {
			/// <param name='entityList' type='MobileCRM.UI.EntityList'>
			var entityName = entityList.entityName;
			var currentView = entityList.currentView;
			// load another views for entity
			MobileCRM.UI.ViewDefinition.loadEntityViews(entityName, function (views) {
				/// <param name="views" type="Array"/>
				if (views != undefined && views.length > 0) {
					for (var i in views) {
						var viewName = views[i].name;
						if (viewName !== currentView) {
							MobileCRM.UI.EntityList.selectView(viewName);
							return;
						}
					}
				}
			}, MobileCRM.bridge.alert, null);
		}, MobileCRM.bridge.alert, null);
```