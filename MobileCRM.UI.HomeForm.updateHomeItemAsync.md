[v10.2] Updates specified HomeItem in specific group.

## Arguments

**Argument** | **Type** | Description
---|---|---
**items** | **Array** | A list of group and subgroups representing the path to the home item.
**title** | **String** | The title for the home item.
**subTitle** | **String** | The title for the home item.
**badge** | **String** | The title for the home item.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to update title, subtitle and badge of a home form item.

```javascript
var items = ['#Main Group', '#Subgroup', '@@My html;file://myIFrame.html'];
MobileCRM.UI.HomeForm.updateHomeItemAsync(items, "My iFrame", "My subtitle", "1", MobileCRM.bridge.alert);
```