This example demonstrates how to open a document in explicitly specified program using command line arguments (Windows only!).

```javascript
var documentPath = "c:\\Desktop\\test.txt";
var notePad = "c:\\windows\\system32\\notepad.exe"
MobileCRM.Platform.openDocument(notePad, "text/plain", documentPath, MobileCRM.bridge.alert, null);
```