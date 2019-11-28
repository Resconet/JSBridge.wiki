Following example creates the fetch entity for account with filter on entities starting with letter "a".

```javascript
var entity = new MobileCRM.FetchXml.Entity("account");
entity.addAttributes();
var filter = new MobileCRM.FetchXml.Filter();
filter.where("name", "like", "a%");
entity.filter = filter;
```