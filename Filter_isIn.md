Following example creates the fetch entity for account with filter on entities with address in Boston and Redmond.

```javascript
var entity = new MobileCRM.FetchXml.Entity("account");
entity.addAttributes();
var filter = new MobileCRM.FetchXml.Filter();
filter.isIn("address1_city", ["Boston", "Redmond"]);
entity.filter = filter;
```