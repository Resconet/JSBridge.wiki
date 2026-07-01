[v10.1] Shows new MobileReport form. Source for the report can be defined either as list of <see cref="MobileCRM.Reference">MobileCRM.Reference</see> objects or as FetchXML query.

<p>If both types of source are passed, user can select which one to use.</p><p>This method is not available under Essential license.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**report** | **MobileCRM.Reference** | Optional reference to the resco_mobilereport entity that will be pre-selected.
**source** | **MobileCRM.Reference[]** | The list of entity references used as report input.
**fetchXML** | **String** | The fetch XML defining the entity (entities) query used as report input.
**failed** | **function(errorMsg)** | A callback which is called in case of error.
**scope** | **Object** | The scope for callbacks.
