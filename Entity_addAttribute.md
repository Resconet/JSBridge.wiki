Following example creates the fetch entity for account with two attributes.

```javascript
var entity = new MobileCRM.FetchXml.Entity("account");
entity.addAttribute("accountid");
entity.addAttribute("name");
entity.addAttribute("address1_line1");
```