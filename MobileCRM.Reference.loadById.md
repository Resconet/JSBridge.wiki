Asynchronously loads the CRM reference.

## Arguments

**Argument** | **Type** | Description
---|---|---
**entityName** | **String** | An entity name
**id** | **String** | The reference ID.
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> will carry an instance of <see cref="MobileCRM.Reference">MobileCRM.Reference</see> object.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
