Initializes the Localization object.

<p>Method loads the string table asynchronously and calls either the <b>errorCallback</b> with error message or the <b>callback</b> with initialized Localization object.</p><p>All other functions will return the default or empty string before the initialization finishes.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**callback** | **function(config)** | The callback function that is called asynchronously with initialized Localization object as argument.
**errorCallback** | **function(errorMsg)** | The errorCallback which is to be called in case of error.
**scope** | **Object** | The scope for callbacks.
