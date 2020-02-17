# MobileCRM.Reference Object

Represents an entity reference which provides the minimum information about an entity.

### Properties

**Property** | **Type** | Description
---|---|---
**entityName** | **String** | The logical name of the reference, e.g. "account".
**id** | **String** | GUID of the existing entity or null for new one.
**isNew** | **Boolean** | Indicates whether the entity is newly created.
**primaryName** | **String** | The human readable name of the reference, e.g. "Alexandro".
### Methods

**Method** | Description
---|---
**[constructor](MobileCRM.Reference.constructor)** | Constructs an instance of <see cref="MobileCRM.Reference">MobileCRM.Reference</see> object.
**[toString](MobileCRM.Reference.toString)** | Prints the reference primary name into string.
### Functions

**Function** | Description
---|---
**[loadAsync](MobileCRM.Reference.loadAsync)** | Asynchronously loads the CRM reference.
**[loadById](MobileCRM.Reference.loadById)** | Asynchronously loads the CRM reference.
