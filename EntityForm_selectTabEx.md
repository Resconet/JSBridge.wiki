This example demonstrates how to select the associated contacts tab on the account entity form without requesting its object.

```javascript
MobileCRM.UI.EntityForm.selectTabEx("contact.parentcustomerid.account", MobileCRM.bridge.alert, null);
```