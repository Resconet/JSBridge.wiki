This example demonstrates how to enable/disable specific status command - in our case it disables the &quot;Disqualified - Cannot Contact&quot; status on Lead form.

```javascript
MobileCRM.UI.EntityForm.enableCommand("ChangeStatus", false, 5); // The value "5" is the status code for "Disqualified - Cannot Contact" status on Lead entity
```