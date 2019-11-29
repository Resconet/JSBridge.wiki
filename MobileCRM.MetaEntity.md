# MobileCRM.MetaEntity Object

Represents an entity metadata.

### Properties

**Property** | **Type** | Description
---|---|---
**isEnabled** | **Boolean** | Indicates whether an entity is enabled. This field is used for limited runtime customization.
**isExternal** | **Boolean** | Indicates whether an entity stores data from external  sources Exchange/Google.
**name** | **String** | Gets the entity (logical) name.
**objectTypeCode** | **Number** | Gets the unique entity type code.
**primaryFieldName** | **String** | The name of the entity primary field (name) property.
**primaryKeyName** | **String** | The name of the entity primary key property.
**relationshipName** | **String** | Gets the name of the many-to-many relationship name. Defined only for intersect entities.
**statusFieldName** | **String** | Gets the status property name. In general it is called "statuscode" but there are exceptions.
**uploadOnly** | **Boolean** | Indicates whether this entity can be downloaded during synchronization.
**attributes** | **Number** | Gets additional entity attributes.
### Methods

**Method** | Description
---|---
**[canAppendTo](MobileCRM.MetaEntity.canAppendTo)** | Checks whether the user has permission to append a child <b>To</b> a this parent entity.
**[canCreate](MobileCRM.MetaEntity.canCreate)** | Checks whether the current user has create permission on the entity type.
**[canDelete](MobileCRM.MetaEntity.canDelete)** | Checks whether the current user has create permission on the entity type.
**[canRead](MobileCRM.MetaEntity.canRead)** | Checks whether the current user has read permission on the entity type.
**[canWrite](MobileCRM.MetaEntity.canWrite)** | Checks whether the current user has write permission on the entity type.
**[getDepth](MobileCRM.MetaEntity.getDepth)** | Gets the permission depth.
**[getProperty](MobileCRM.MetaEntity.getProperty)** | Gets the MetaProperty object describing the CRM attribute (field) properties.
### Functions

**Function** | Description
---|---
**[loadByName](MobileCRM.MetaEntity.loadByName)** | Gets the MetaEntity by its name.
