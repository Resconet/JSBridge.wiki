Following example creates the fetch entity for account with ascending order by "name" field.

```javascript
var entity = new MobileCRM.FetchXml.Entity("account");
entity.addAttributes();
entity.orderBy("name", false);
```