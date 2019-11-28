This example demonstrates how to call native email client and send message to specific email address.

```javascript
MobileCRM.Platform.email(
	"someone@example.com",				/// email address
	"Test Subject",						/// email subject
	"Hi, This is Resco email.",			/// email body
	MobileCRM.bridge.alert
);
```