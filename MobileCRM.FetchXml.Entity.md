# MobileCRM.FetchXml.Entity Object

Represents a FetchXml query root entity.

### Properties

**Property** | **Type** | Description
---|---|---
**allattributes** | **Boolean** | Indicates whether to fetch all attributes instead of explicitly chosen set.
**attributes** | **Array** | An array of <see cref="MobileCRM.FetchXml.Attribute">MobileCRM.FetchXml.Attribute</see> objects.
**filter** | **MobileCRM.FetchXml.Filter** | A query filter.
**linkentities** | **Array** | An array of <see cref="MobileCRM.FetchXml.LinkEntity">MobileCRM.FetchXml.LinkEntity</see> objects.
**name** | **String** | An entity logical name.
**order** | **Array** | An array of <see cref="MobileCRM.FetchXml.Order">MobileCRM.FetchXml.Order</see> objects.
### Methods

**Method** | Description
---|---
**[constructor](MobileCRM.FetchXml.Entity.constructor)** | Constructs an instance of <see cref="MobileCRM.FetchXml.Entity">MobileCRM.FetchXml.Entity</see> object.
**[addAttribute](MobileCRM.FetchXml.Entity.addAttribute)** | Adds an entity attribute to the fetch query.
**[addAttributes](MobileCRM.FetchXml.Entity.addAttributes)** | Adds all entity attributes to the fetch query.
**[addFilter](MobileCRM.FetchXml.Entity.addFilter)** | Adds a filter for this fetch entity.
**[addLink](MobileCRM.FetchXml.Entity.addLink)** | Adds an entity link (join) to the fetch query.
**[orderBy](MobileCRM.FetchXml.Entity.orderBy)** | Adds an order by statement to the fetch query.
**[removeLink](MobileCRM.FetchXml.Entity.removeLink)** | Removes an entity link from the fetch query.
