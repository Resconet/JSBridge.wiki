

```javascript
MobileCRM.Application.directoryExists("TestData/MyFolder", function (exists) {
	MobileCRM.bridge.alert(exists ? "Exists" : "Doesn't exist");
}, MobileCRM.bridge.alert)
```