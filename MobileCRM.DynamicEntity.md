# MobileCRM.DynamicEntity Object

Represents a CRM entity, with only a subset of properties loaded.

### Properties

**Property** | **Type** | Description
---|---|---
**entityName** | **String** | The logical name of the entity, e.g. "account".
**id** | **String** | GUID of the existing entity or null for new one.
**isNew** | **Boolean** | Indicates whether the entity is newly created.
**isOnline** | **Boolean** | Indicates whether the entity was created by online request or from local data.
**forceDirty** | **Boolean** | Indicates whether to force save the provided properties even if not modified. Default behavior is to save only properties that were modified.
**primaryName** | **String** | The human readable name of the entity, e.g. "Alexandro".
**properties** | **Object** | An object with entity properties, e.g. {firstname:"Alexandro", lastname:"Puccini"}.
### Methods

**Method** | Description
---|---
**[constructor](MobileCRM.DynamicEntity.constructor)** | Constructs an instance of <see cref="MobileCRM.DynamicEntity">MobileCRM.DynamicEntity</see> object.
**[save](MobileCRM.DynamicEntity.save)** | Performs the asynchronous CRM create/modify entity command.
**[save](MobileCRM.DynamicEntity.save)** | Performs the asynchronous CRM create/modify entity command.
**[saveAsync](MobileCRM.DynamicEntity.saveAsync)** | Performs the asynchronous CRM create/modify entity command.
### Functions

**Function** | Description
---|---
**[createNew](MobileCRM.DynamicEntity.createNew)** | Creates the MobileCRM.DynamicEntity object representing new entity.
**[deleteAsync](MobileCRM.DynamicEntity.deleteAsync)** | Asynchronously deletes the CRM entity.
**[deleteById](MobileCRM.DynamicEntity.deleteById)** | Asynchronously deletes the CRM entity.
**[deleteMultiple](MobileCRM.DynamicEntity.deleteMultiple)** | Saves an entity instance to storage.Where the entity is stored is determined by how it was loaded: online / offline.
**[downloadAttachment](MobileCRM.DynamicEntity.downloadAttachment)** | [v9.1] Initiates the attachment download for specified entity.
**[downloadAttachmentAsync](MobileCRM.DynamicEntity.downloadAttachmentAsync)** | [v9.1] Initiates the attachment download for specified entity.
**[loadAsync](MobileCRM.DynamicEntity.loadAsync)** | Asynchronously loads the CRM entity properties.
**[loadById](MobileCRM.DynamicEntity.loadById)** | Asynchronously loads the CRM entity properties.
**[loadDocumentBody](MobileCRM.DynamicEntity.loadDocumentBody)** | Asynchronously loads the document body for specified entity.
**[loadDocumentBodyAsync](MobileCRM.DynamicEntity.loadDocumentBodyAsync)** | Asynchronously loads the document body for specified entity.
**[saveDocumentBody](MobileCRM.DynamicEntity.saveDocumentBody)** | [v10.0]Asynchronously saves the document body for specified entity.
**[saveDocumentBodyAsync](MobileCRM.DynamicEntity.saveDocumentBodyAsync)** | [v10.0]Asynchronously saves the document body for specified entity.
**[saveMultiple](MobileCRM.DynamicEntity.saveMultiple)** | Saves an entities instances to storage.Where the entity is stored is determined by how it was loaded: online / offline.
**[unzipDocumentBody](MobileCRM.DynamicEntity.unzipDocumentBody)** | [v9.1] Asynchronously unpacks the document body (assumes it's a zip file) for specified entity.
