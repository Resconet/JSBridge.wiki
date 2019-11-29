## Arguments

**Argument** | **Type** | Description
---|---|---
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> will carry an object with properties <b>latitude</b> and <b>longitude</b>.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
**age** | **Number** | Max age in seconds to accept GPS.
**precision** | **Number** | Desired accuracy in meters.
**timeout** | **Number** | Timeout in milliseconds (since v10.1).



```javascript

```