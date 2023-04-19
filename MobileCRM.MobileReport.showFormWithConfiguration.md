## Arguments

**Argument** | **Type** | Description
---|---|---
**report** | **MobileCRM.Reference** | Optional reference to the resco_mobilereport entity that will be pre-selected.
**source** | **MobileCRM.Reference[]** | The list of entity references used as report input.
**fetchXML** | **String** | The fetch XML defining the entity (entities) query used as report input.
**paramString** | **String** | Run report form <see cref="https://docs.resco.net/wiki/Configure_Run_Report_command#Configuration_string">Configuration string</see> in JSON format.
**failed** | **function(errorMsg)** | A callback which is called in case of error.
**scope** | **Object** | The scope for callbacks.
