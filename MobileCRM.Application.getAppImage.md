Gets the colorized application image. It is taken either from customization package or from application bundle.

## Arguments

**Argument** | **Type** | Description
---|---|---
**imageName** | **String** | Defines the image name (e.g. &quot;Buttons.Call.png&quot;).
**colorize** | **String** | If the image supports colorization, this value defines the colorization color. It can be either integer with RGB value or the application color name as defined in <see cref="MobileCRM.Application.getAppColor">MobileCRM.Application.getAppColor</see>. Leave null if no colorization is desired.
**success** | **function(result)** | A callback function for successful asynchronous result. The <b>result</b> will carry a String object with &quot;data:&quot; URL containing base64-encoded colorized application image.
**failed** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
