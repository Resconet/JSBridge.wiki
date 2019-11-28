This example demonstrates how to open an iFrame form located in a sub-group of the home item.

```javascript
var items = ['#Main Group', '#Subgroup', '@@My html;file://myIFrame.html'];
MobileCRM.UI.HomeForm.openHomeGroupItemAsync(items, MobileCRM.bridge.alert, null);
```