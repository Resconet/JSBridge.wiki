[v10.0] Serializes the Fetch object to XML.

## Arguments

**Argument** | **Type** | Description
---|---|---
**success** | **function(String)** | A callback function for successful asynchronous result. The <b>result</b> argument will carry the XML representation of the Fetch object.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
