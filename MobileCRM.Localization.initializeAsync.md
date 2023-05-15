[v10.0] Initializes the Localization object.

<p>Method loads the string table asynchronously and resolves pending promise with initialized Localization object.</p><p>All other functions will return the default or empty string before the initialization finishes.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**regularExpression** | **string** | Optional regular expression defining a subset of localization keys. Refer to <see cref="https://msdn.microsoft.com/en-us/library/az24scfc(v=vs.110).aspx">Regular Expression Language - Quick Reference</see>. Set to null to obtain whole localization.
