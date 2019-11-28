Following example creates the fetch entity for account with filter on entities containing "555" in phone number.

```javascript
var entity = new MobileCRM.FetchXml.Entity("account");
entity.addAttributes();
var filter = new MobileCRM.FetchXml.Filter();
filter.contains("telephone1", "555");
entity.filter = filter;
```