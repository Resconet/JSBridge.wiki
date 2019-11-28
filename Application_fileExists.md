

```javascript
MobileCRM.Application.fileExists("TestData/MyFile.txt", function (exists) {
	MobileCRM.bridge.alert(exists ? "Exists" : "Doesn't exist");
}, MobileCRM.bridge.alert)
```