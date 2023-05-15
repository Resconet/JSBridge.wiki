[v9.1] Asynchronously unpacks the document body (assumes it's a zip file) for specified entity.

## Arguments

**Argument** | **Type** | Description
---|---|---
**entityName** | **String** | The logical name of the entity, in most cases the "annotation".
**id** | **String** | GUID of the existing entity or null for new one.
**targetDir** | **String** | The relative path of the target directory within the application storage.
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> argument will carry the string with base64-encoded data.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
