Asynchronously gets the list of files from the application local data.

## Arguments

**Argument** | **Type** | Description
---|---|---
**path** | **String** | Defines the relative path of the Directory in the application local data.
**success** | **function(result)** | A callback function which carry the array of files names in the directory.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
