## Arguments

**Argument** | **Type** | Description
---|---|---
**entity** | **MobileCRM.Reference** | The reference to the entity that the report is related to.
**source** | **MobileCRM.Reference[]** | The list of entity references used as report input.
**fetchXML** | **String** | The fetch XML defining the entity (entities) query used as report input.
**failed** | **function(errorMsg)** | A callback which is called in case of error.
**scope** | **Object** | The scope for callbacks.
