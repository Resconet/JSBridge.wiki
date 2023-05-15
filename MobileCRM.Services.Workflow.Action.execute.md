[v11.2] Asynchronously executes custom workfow action on the server.

## Arguments

**Argument** | **Type** | Description
---|---|---
**actionName** | **String** | The unique name of the custom action to execute.
**parameters** | **Object** | The object containing the parameters for the custom action.
**success** | **function(string)** | A callback function for successful asynchronous result. The <b>result</b> argument will carry the serialized response from the server.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
