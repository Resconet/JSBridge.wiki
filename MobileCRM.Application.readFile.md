Reads the file from the application local data and asynchronously gets its content.

## Arguments

**Argument** | **Type** | Description
---|---|---
**path** | **String** | Defines the relative path of the file in the application local data.
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> will carry a String object with the file content.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
