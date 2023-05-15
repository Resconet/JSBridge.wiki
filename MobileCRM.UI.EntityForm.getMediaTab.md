Gets the MediaTab object representing the media tab with given name.


This example demonstrates how to work with media tab if media tab exist on form.

```javascript
MobileCRM.UI.EntityForm.requestObject(function (entityForm) {
	// get media tab by its name 
	var media = entityForm.getMediaTab("DocumentAction");
	// bind media tab operations handlers to button onclick event. 
	document.getElementById("capturePhoto").onclick = function () {
		media.capturePhoto();
	};
	document.getElementById("selectPhoto").onclick = function () {
		media.selectPhoto();
	};
	document.getElementById("selectFile").onclick = function () {
		media.selectFile();
	};
	document.getElementById("recordAudio").onclick = function () {
		media.recordAudio();
	};
	document.getElementById("recordVideo").onclick = function () {
		media.recordVideo();
	};
}, MobileCRM.bridge.alert);
```