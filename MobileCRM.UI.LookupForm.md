# MobileCRM.UI.LookupForm Object

This object allows user to select an entity from a configurable list of entity types.

### Properties

**Property** | **Type** | Description
---|---|---
**entities** | **Array** | An array of allowed entity kinds (schema names).
**allowedViews** | **String** | OBSOLETE: Allowed views, or null if all are allowed.
**source** | **MobileCRM.Relationship** | The entity whose property will be set to the chosen value.
**prevSelection** | **MobileCRM.Reference** | The entity whose property will be set to the chosen value.
**allowNull** | **Boolean** | Whether to allow selecting no entity.
**preventClose** | **Boolean** | Whether to prevent closing form without choosing a value.
### Methods

**Method** | Description
---|---
**[addEntityFilter](MobileCRM.UI.LookupForm.addEntityFilter)** | Defines a fetch XML filter for entity records.
**[addView](MobileCRM.UI.LookupForm.addView)** | Appends an entity view to the list of allowed views.
**[show](MobileCRM.UI.LookupForm.show)** | Shows a dialog which allows the user to select an entity from a configurable list of entity types.
**[showAsync](MobileCRM.UI.LookupForm.showAsync)** | Shows a dialog which allows the user to select an entity from a configurable list of entity types.
