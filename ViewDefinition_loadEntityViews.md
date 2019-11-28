This example demonstrates how to load entity existing views.

```javascript
function loadViews(entityName) {
	MobileCRM.UI.ViewDefinition.loadEntityViews(
		entityName,
		function (views) {
			/// <param name="views" type="Array"/>
			if (views != undefined && views.length > 0) {
				var viewNames = "";
				for (var i in views) {
					viewNames += views[i].name;
				}
				MobileCRM.bridge.alert(viewNames);
			}
		},
		MobileCRM.bridge.alert,
		null
	);
}
```