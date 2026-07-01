[v12.3]Asynchronously gets the access token for the specified resource URL (limited to Microsoft environment without MSAL).

## Arguments

**Argument** | **Type** | Description
---|---|---
**resourceUrl** | **String** | The resource.
**successCallback** | **function(textAccessToken)** | A callback function what is called asynchronously with serialized <b>access token</b> as argument.
**failureCallback** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
