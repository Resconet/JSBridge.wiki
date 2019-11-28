This example demonstrates how to get the localized label for certain view for Account entity.

```javascript
MobileCRM.Localization.initialize(startPointFn, MobileCRM.bridge.alert);

function startPointFn(localization) {
	var viewLabel = MobileCRM.Localization.getComponentLabel("account", "View", "Custom View");
	MobileCRM.bridge.alert(viewLabel);
}
```