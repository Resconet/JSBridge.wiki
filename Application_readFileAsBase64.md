This example demonstrates how to load the image from application storage if exists and show it in &lt;img&gt; element.

```javascript
var imagePath = "Images/MobileCrm/Images.MonoTouch/Logo/Logo@2x.png";
MobileCRM.Application.fileExists(imagePath, function (exists) {
	if (exists) {
		MobileCRM.Application.readFileAsBase64(imagePath, function (data) {
			var imgElement = document.getElementById("test-image");
			if (imgElement)
				imgElement.src = "data:image/jpeg;base64," + data;
		}, MobileCRM.bridge.alert);
	}
	else
		MobileCRM.bridge.alert("File '"+ imagePath +"' doesnt'exist");
});
```