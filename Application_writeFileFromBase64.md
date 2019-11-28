This example demonstrates how to store the image data into application storage root and show it in &lt;img&gt; element using relative URL.

```javascript
function saveAndShowImage(base64ImageData) {
	/// <param name="base64ImageData" type="String">String containing base64-encoded image data.</param>
	MobileCRM.Application.writeFileFromBase64("ExternalImage.jpg", base64ImageData, function () {
		var imgElement = document.getElementById("test-image");
		imgElement.src = "../ExternalImage.jpg"; // Offline HTML is opened from the WWW folder and image was stored into the root folder
	}, MobileCRM.bridge.alert);
}
```