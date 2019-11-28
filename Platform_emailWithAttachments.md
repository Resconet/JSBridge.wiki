This example demonstrates how to call native email client or MobileCRM HTML emails with attachments.

```javascript
function sendEmail(filePath) {
	var attachments = [];				/// Array attachments to send. Element must be a full path or a reference to a note.
	attachments.push(filePath);

	MobileCRM.Platform.emailWithAttachments(
		"someone@example.com",				/// email address
		"Test Subject",					/// email subject
		"Hi, This is Resco email.",			/// email body
		attachments,
		null, null,
		endTest, null
	);
}
```