Enables platform-specific pinch zoom gesture.

<p>After calling this method, it is possible to use the pinch gesture to control the content zoom. This functionality is implemented only on Android. Other platforms either do not support zoom or it is controlled by the HTML viewport meta tag.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**enable** | **Boolean** | Indicates whether to enable or disable zooming support.

This example demonstrates how to enable zooming on Android iFrame. Method "enableZoom" has dummy implementation on other platforms.

```javascript
MobileCRM.bridge.enableZoom(true);
```