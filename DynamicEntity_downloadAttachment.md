This example demonstrate how to download the note attachment image and set it into &lt;img&gt; element.

```javascript
function downloadNoteAttachment(noteId) {
	MobileCRM.DynamicEntity.downloadAttachment("annotation", noteId, function (base64str) {
		/// <param name='base64str' type='String'>parameter contains a string with base64-encoded attachment data.</param>
		var imgElement = document.getElementById("img-result");
		if (imgElement)
			imgElement.setAttribute("src", "data:;base64," + base64str); // set the "src" attribute for out <img> element
	}, MobileCRM.bridge.alert, null);
}
```