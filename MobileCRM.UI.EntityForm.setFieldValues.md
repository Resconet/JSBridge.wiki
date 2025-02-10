[v18.0] Sets several field values on entity record loaded on this EntityForm.

## Arguments

**Argument** | **Type** | Description
---|---|---
**changes** | **{ [fieldName: string]: any }** | An object defining field changes that has to be done on form entity record.

This example demonstrates how to change several fields on Account record which is currently edited on entity form.

```javascript
MobileCRM.UI.EntityForm.setFieldValues({
	primarycontactid: new MobileCRM.Reference("contact", primaryContactId), // lookup field requires Reference object
	fax: "555-555-55", // text field
	address1_shippingmethodcode: 4, // OptionSet value (UPS shipping)
	address1_utcoffset: -1, // Whole number field
})
	.then(result => {
	if (result) {
		onCompleted();
	}
	else {
		displayError("Unexpected error setting entity record fields.");
	}
})
	.catch(error => displayError(`Error setting entity record fields: ${error}`));
```