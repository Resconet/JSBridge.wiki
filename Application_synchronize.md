This example demonstrates how to initiate the application synchronization.

```javascript
// Following line initiates immediate foreground synchronization.
// If required "Sync login" is active, it causes all forms being closed and "Sync Login" form is being shown.
MobileCRM.Application.synchronize(false);

// Following line initiates the background synchronization, if the last synchronization was performed before given Date.
// It requires "Save password" being active and "Sync login" inactive
MobileCRM.Application.synchronize(true, new Date("Dec 25, 2017"));
```