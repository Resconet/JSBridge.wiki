This example demonstrates how to get the metadata object.

```javascript
MobileCRM.Metadata.requestObject(function (metadata) {
	var metaEntity = MobileCRM.Metadata.getEntity("account");
	var latitudeProp = metaEntity.getProperty("address1_latitude");
	var longitudeProp = metaEntity.getProperty("address1_longitude");
	// contains entity what has child ("invoicedetail","salesorder",...);
	var childrenMap = metadata._childParentMap;
	for (var i in childrenMap) {
		// Parent for children (invoice has invoicedetail;)
		var entityParent = entity.getEntityParent(i);
	}
}, MobileCRM.bridge.alert);
```