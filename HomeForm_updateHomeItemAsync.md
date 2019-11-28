This example demonstrates how to update title, subtitle and badge of a home form item.

```javascript
var items = ['#Main Group', '#Subgroup', '@@My html;file://myIFrame.html'];
MobileCRM.UI.HomeForm.updateHomeItemAsync(items, "My iFrame", "My subtitle", "1", MobileCRM.bridge.alert);
```