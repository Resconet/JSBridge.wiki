This example demonstrates how to change the DOM element color to specific color from application theme defined in Woodford.

```javascript
MobileCRM.Application.getAppColor("ListForeground", function (color) {
	/// <param name="color" type="String">String containing the color definition (e.g. "#FF0000" for red color).</param>
	if (color) {
		MobileCRM.bridge.alert("ListForeground color = " + color);
		var element = document.getElementById("mainTable");
		if (element)
			element.style.color = color;
	}
});
```