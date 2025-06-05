# MobileCRM.UI.EntityList Object

[v9.2] Represents the Javascript equivalent of native entity list object.

### Properties

**Property** | **Type** | Description
---|---|---
**allowAddExisting** | **Boolean** | Gets or sets whether adding an existing entity is allowed.
**allowCreateNew** | **Boolean** | Gets or sets whether create a new entity (or managing the N:N entities in the case of N:N list) is allowed.
**allowedDocActions** | **Number** | Gets or sets a mask of document actions (for Note and Sharepoint document lists).
**allowSearch** | **Boolean** | Gets or sets whether to show the search bar.
**autoWideWidth** | **String** | Gets the view auto width pixel size.
**context** | **Object** | [v10.0] Gets the specific context object for onChange, onSave and onCommand handlers.<p>The onSave context contains property &quot;entities&quot; with the list of all changed entities and property &quot;errorMessage&quot; which can be used to cancel the save process with certain error message.</p><p>The onChange handler context contains &quot;entities&quot; property with the list of currently changed entities (typically just one entity) and property &quot;propertyName&quot; with the field name that was changed.</p><p>Command handler context contains the &quot;cmdParam&quot; property and &quot;entities&quot; property with the list of currently selected entities.</p>
**entityName** | **String** | Gets the name of the entities in this list.
**flipMode** | **Number** | Gets or sets the flip configuration (which views to show and which one is the initial).
**hasMapViews** | **Boolean** | Gets whether the list has a view that can be displayed on map.
**hasCalendarViews** | **Boolean** | Gets or sets whether there is a view with &quot;CalendarFields&quot;.
**hasMoreButton** | **Boolean** | Gets whether the list needs a more button.
**internalName** | **String** | Gets the internal list name. Used for localization and image lookup.
**isDirty** | **Boolean** | Gets or sets whether the list is dirty.
**isLoaded** | **Boolean** | Gets or sets whether the list is loaded.
**isMultiSelect** | **Boolean** | Gets whether multi selection is active.
**listButtons** | **Array** | Gets the read-only array of strings defining the list buttons.
**listMode** | **Number** | Gets the current list mode.
**listView** | **MobileCRM.UI._ListView** | Gets the controlled listView control.
**lookupSource** | **MobileCRM.Relationship** | Gets the lookup source. If the list is used for lookup this is the entity whose property is being &quot;looked-up&quot;.
**options** | **Number** | Gets the kinds of views available on the list.
**relationship** | **MobileCRM.Relationship** | Gets the relation source and related entity. &quot;null&quot;, if there is no relationship (if it is not an associated list).
**selectedEntity** | **MobileCRM.DynamicEntity** | Gets currently selected entity. &quot;null&quot;, if there&apos;s no selection.
**uniqueName** | **Number** | Gets or sets the unique name of the list. Used to save/load list specific settings.
### Methods

**Method** | Description
---|---
**[suspendSave](MobileCRM.UI.EntityList.suspendSave)** | [v10.0] Suspends current &quot;onSave&quot; validation and allows performing another asynchronous tasks to determine the validation result
### Functions

**Function** | Description
---|---
**[clickCell](MobileCRM.UI.EntityList.clickCell)** | 
**[onCellClick](MobileCRM.UI.EntityList.onCellClick)** | [v18.1] Binds or unbinds the handler for onCellClick event on EntityList.
**[onChange](MobileCRM.UI.EntityList.onChange)** | [v10.0] Binds or unbinds the handler for onChange event on EntityList.
**[onClick](MobileCRM.UI.EntityList.onClick)** | [v10.1] Binds or unbinds the handler for onClick event on EntityList.
**[onCommand](MobileCRM.UI.EntityList.onCommand)** | Binds or unbinds the handler for EntityList command.
**[onSave](MobileCRM.UI.EntityList.onSave)** | [v10.0] Binds or unbinds the handler for onSave event on EntityList.
**[reload](MobileCRM.UI.EntityList.reload)** | Initiates asynchronous entity list reload.
**[requestEditedEntities](MobileCRM.UI.EntityList.requestEditedEntities)** | [v10.0] Asynchronously gets the list of entities that were changed on the list.
**[requestObject](MobileCRM.UI.EntityList.requestObject)** | Requests the EntityList object.
**[runCommand](MobileCRM.UI.EntityList.runCommand)** | Executes the list/button command attached to this entity list.
**[selectView](MobileCRM.UI.EntityList.selectView)** | Selects specified EntityList view.
**[setDataSource](MobileCRM.UI.EntityList.setDataSource)** | Deprecated: Please use setDataSourceFactory instead. Sets the entity list data source replacement.
**[setDataSourceFactory](MobileCRM.UI.EntityList.setDataSourceFactory)** | [v11.0.2] Sets the entity list data source replacement factory.
**[setEntityProperty](MobileCRM.UI.EntityList.setEntityProperty)** | [v10.1] Sets the value of the entity property.
**[setPrimaryCommand](MobileCRM.UI.EntityList.setPrimaryCommand)** | Overrides the entity list&apos;s primary command button.
**[startEditCell](MobileCRM.UI.EntityList.startEditCell)** | 
