This Example demonstrate how to get current localization loaded language.

```javascript
MobileCRM.Localization.getLoadedLangId(startPointFn, MobileCRM.bridge.alert, null);

function startPointFn(loadedLangId) {
	// returns the localized loaded language id ("EN" for English);
	var langId = loadedLangId;
	MobileCRM.bridge.alert(loadedLangId);
}
```