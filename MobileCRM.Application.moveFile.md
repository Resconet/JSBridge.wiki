Asynchronously moves the application local file to another location.

## Arguments

**Argument** | **Type** | Description
---|---|---
**src** | **String** | Defines the relative path of the source file in the application local data.
**dst** | **String** | Defines the relative path of the destination file in the application local data.
**success** | **function(result)** | A callback function which is called in case of successful asynchronous result.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
