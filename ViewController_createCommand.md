This example demonstrates how to set the command buttons for a WebController. It will set two commands on primary command button for switching to previous/next tab on a form.

```javascript
// Create primary command on form with two options
MobileCRM.UI.ViewController.createCommand(
	true,
	['Previous', 'Next'],
	function (command) {
		MobileCRM.UI.EntityForm.requestObject(
			function (entityForm) {
				// Handle command and select previous/next tab on the form
				if (command == 'Previous')
					entityForm.form.selectedViewIndex--;
				else
					entityForm.form.selectedViewIndex++;
				return true;
			}
		);
	},
	null
);
```