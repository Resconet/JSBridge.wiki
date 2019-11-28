This example demonstrates how to update title, subtitle, badge and visibility for a list of home items

```javascript
MobileCRM.UI.HomeForm.updateHomeItems([{
	path: "@Dashboard",
	title: "Sales Summary",
	subTitle: "Monthly statistics"
}, {
	path: "contact",
	isVisible: false
}, {
	path: "opportunity",
	isVisible: true
}
]);
```