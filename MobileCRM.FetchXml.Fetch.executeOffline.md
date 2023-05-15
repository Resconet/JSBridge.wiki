[v8.0] Performs the offline CRM Fetch request regardless of the app online/offline mode.

## Arguments

**Argument** | **Type** | Description
---|---|---
**output** | **String** | A string defining the output format: Array, JSON, XML or DynamicEntities.
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> argument will carry the objects array of type specified by <b>output</b> argument.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
