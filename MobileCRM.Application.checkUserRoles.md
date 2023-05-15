Checks whether the current user is member of the passed roles. Role can be either the Guid (aeb33d0f-89b4-e111-9c9a-00155d0b710a) or the role Name.

## Arguments

**Argument** | **Type** | Description
---|---|---
**roles** | **Array(String)** | Defines the roles to check.
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> will carry a number with the count of matching roles.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
