[v8.0] Close the specified HomeItem.

## Arguments

**Argument** | **Type** | Description
---|---|---
**name** | **String** | The name of the HomeItem to be opened. It can be either the entity logical name (e.g. &quot;contact&quot;), custom name as defined in Woodford or one of following special names: &quot;@Dashboard&quot;, &quot;@Map&quot;, &quot;@activity&quot;, &quot;@Tourplan&quot;,&quot;@CallImport&quot;,&quot;@Setup&quot;,&quot;@About&quot;.
**errorCallback** | **function(errorMsg)** | The errorCallback which is called in case of error.
**scope** | **Object** | The scope for callbacks.

This example demonstrates how to close Dashboard item from the home form replacement iFrame.

```javascript
MobileCRM.UI.HomeForm.closeHomeItemAsync("@Dashboard", MobileCRM.bridge.alert, null);
```