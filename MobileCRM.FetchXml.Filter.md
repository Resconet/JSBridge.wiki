# MobileCRM.FetchXml.Filter Object

Represents a FetchXml filter statement. A logical combination of <see cref="MobileCRM.FetchXml.Condition">Conditions</see> and child-filters.

### Properties

**Property** | **Type** | Description
---|---|---
**conditions** | **Array** | An array of <see cref="MobileCRM.FetchXml.Condition">Condition</see> objects.
**filters** | **Array** | An array of <see cref="MobileCRM.FetchXml.Filter">Filter</see> objects representing child-filters.
**type** | **String** | Defines the filter operator ("or" / "and").
### Methods

**Method** | Description
---|---
**[between](MobileCRM.FetchXml.Filter.between)** | Adds a condition that the passed attribute is between the passed bounds.
**[contains](MobileCRM.FetchXml.Filter.contains)** | Adds a condition that the passed column starts with the passed string.
**[isIn](MobileCRM.FetchXml.Filter.isIn)** | Adds a attribute inclusion condition to the filter.
**[notIn](MobileCRM.FetchXml.Filter.notIn)** | Adds a attribute inclusion condition to the filter.
**[startsWith](MobileCRM.FetchXml.Filter.startsWith)** | Adds a condition that the passed column value contains the passed string.
**[where](MobileCRM.FetchXml.Filter.where)** | Adds a attribute condition to the filter.
