Following example creates the fetch entity for account with linked primary contact.

```javascript
var entity = new MobileCRM.FetchXml.Entity("account");
entity.addAttributes();
var linkEntity = entity.addLink("contact", "parentcustomerid", "accountid", "outer");
linkEntity.addAttribute("fullname");
```