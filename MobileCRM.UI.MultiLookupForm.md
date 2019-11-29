# MobileCRM.UI.MultiLookupForm Object

[v9.3] This object allows user to select a list of entities from a configurable list of entity types. Derived from LookupForm so you can use the addView() and addEntityFilter() methods.

### Properties

**Property** | **Type** | Description
---|---|---
**entities** | **Array** | An array of allowed entity kinds (schema names).
**source** | **MobileCRM.Relationship** | The entity whose property will be set to the chosen value.
**dataSource** | **MobileCRM.Reference[]** | The list of entities that should be displayed as selected.
**prevSelection** | **MobileCRM.Reference** | The entity whose property will be set to the chosen value.
**allowNull** | **Boolean** | Whether to allow selecting no entity.
**preventClose** | **Boolean** | Whether to prevent closing form without choosing a value.
### Methods

**Method** | Description
---|---
**[addEntityFilter](MobileCRM.UI.MultiLookupForm.addEntityFilter)** | Defines a fetch XML filter for entity records.
**[addView](MobileCRM.UI.MultiLookupForm.addView)** | Appends an entity view to the list of allowed views.
**[show](MobileCRM.UI.MultiLookupForm.show)** | Shows a dialog which allows the user to select a list of entities from a configurable list of entity types.
**[showAsync](MobileCRM.UI.MultiLookupForm.showAsync)** | Shows a dialog which allows the user to select a list of entities from a configurable list of entity types.
