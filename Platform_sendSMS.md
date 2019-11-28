This example demonstrates how to open sms application with predefined telephone number and message text.

```javascript
MobileCRM.Platform.sendSMS("123-456-789", "This sms was sent using RESCO MobileCRM JSBridge api.",
	function (err) {
		MobileCRM.bridge.alert("Send SMS failed.\nErr: " + err);
	}
);
```