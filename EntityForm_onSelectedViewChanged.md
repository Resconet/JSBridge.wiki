This example demonstrates how to handle the tab (view) selection. It disables the address items when the Address tab is selected on Contact entity form having the parent customer defined.

```javascript
MobileCRM.UI.EntityForm.onSelectedViewChanged(function (entityForm) {
	/// <param name="entityForm" type="MobileCRM.UI.EntityForm"/>
	if (entityForm.context.selectedView == "Address") {
		var entity = entityForm.entity;
		var dv = entityForm.getDetailView("Address");
		var bEnable = !entity.properties.parentcustomerid;
		dv.getItemByName("address1_line1").isEnabled = bEnable;
		dv.getItemByName("address1_city").isEnabled = bEnable;
	}
}, true, null);
```