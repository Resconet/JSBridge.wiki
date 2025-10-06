# MobileCRM.UI.EntityForm Object

Represents the Javascript equivalent of native entity form object.

### Properties

**Property** | **Type** | Description
---|---|---
**associatedViews** | **Array** | Gets the associated views as an array of <see cref="MobileCRM.UI._EntityList">MobileCRM.UI._EntityList</see> objects.
**bulkUpdateItems** | **Array** | A list of entity records editted on this bulk update form.
**canEdit** | **Boolean** | Gets whether the form can be edited.
**canClose** | **Boolean** | Determines if form can be closed, i.e. there are no unsaved data being edited.
**context** | **Object** | Gets the specific context object for onChange and onSave handlers. The onChange context contains single property &quot;changedItem&quot; with the name of the changed detail item and the onSave context contains property &quot;errorMessage&quot; which can be used to break the save process with certain error message.
**controllers** | **Array** | Gets the form controllers (map, web) as an array of <see cref="MobileCRM.UI._Controller">MobileCRM.UI._Controller</see> objects.
**detailViews** | **Array** | Gets the detailView controls  as an array of <see cref="MobileCRM.UI._DetailView">MobileCRM.UI._DetailView</see> objects.
**isBulkUpdateForm** | **Boolean** | Indicates whether the form is bulk update form.
**entity** | **MobileCRM.DynamicEntity** | Gets or sets the entity instance the form is showing.
**form** | **MobileCRM.UI.Form** | Gets the top level form.
**iFrameOptions** | **Object** | Carries the custom parameters that can be specified when opening the form using <see cref="MobileCRM.UI.FormManager">MobileCRM.UI.FormManager</see>.
**isDirty** | **Boolean** | Indicates whether the form  has unsaved data.
**relationship** | **MobileCRM.Relationship** | Defines relationship with parent entity.
**visible** | **Boolean** | Gets whether the underlying form is visible.
**documentView** | **MobileCRM.UI._DocumentView** | NoteForm only. Gets the view containing the note attachment.
### Methods

**Method** | Description
---|---
**[cancelValidation](MobileCRM.UI.EntityForm.cancelValidation)** | Stops the onSave validation and optionally causes an error message to be displayed.
**[getController](MobileCRM.UI.EntityForm.getController)** | Returns the tab controller by its view name.
**[getDetailView](MobileCRM.UI.EntityForm.getDetailView)** | Returns the DetailView by its name.
**[getEntityList](MobileCRM.UI.EntityForm.getEntityList)** | Returns the entity list by its view name.
**[getMediaTab](MobileCRM.UI.EntityForm.getMediaTab)** | Gets the MediaTab object representing the media tab with given name.
**[reactivateEntity](MobileCRM.UI.EntityForm.reactivateEntity)** | Reactivates inactive entity and reloads the form.
**[selectTab](MobileCRM.UI.EntityForm.selectTab)** | [v8.0] Selects the form tab by its name.
**[selectView](MobileCRM.UI.EntityForm.selectView)** | Selects the associated entity list view by its name.
**[setTabVisibility](MobileCRM.UI.EntityForm.setTabVisibility)** | Sets the visibility of the form tab defined by its name.
**[suspendPostSave](MobileCRM.UI.EntityForm.suspendPostSave)** | [v8.2] Suspends current &quot;onPostSave&quot; operations and allows performing another asynchronous tasks before the form is closed.
**[suspendSave](MobileCRM.UI.EntityForm.suspendSave)** | Suspends current &quot;onSave&quot; validation and allows performing another asynchronous tasks to determine the validation result
**[updateAddressFields](MobileCRM.UI.EntityForm.updateAddressFields)** | Sets the address fields according to the current geo-location from platform-specific location service.
### Functions

**Function** | Description
---|---
**[closeWithoutSaving](MobileCRM.UI.EntityForm.closeWithoutSaving)** | Closes the form ignoring all changes that have been made on it.
**[enableCommand](MobileCRM.UI.EntityForm.enableCommand)** | Enables or disables the form command.
**[executeCommandByName](MobileCRM.UI.EntityForm.executeCommandByName)** | [v8.1] Execute the command with the passed name. The command must exist and must be enabled.
**[isViewMaximized](MobileCRM.UI.EntityForm.isViewMaximized)** | [v8.1] Inspects whether the passed view is maximized or restored.
**[leaveUiTransaction](MobileCRM.UI.EntityForm.leaveUiTransaction)** | [v18.0] Provides means to control concurrent access to data by form logic and background sync. This method releases the last clearance obtained by successful call to tryEnterUiTransaction. Can be called even if all clearances are already released or were not obtained at all. See tryEnterUiTransaction for more info.
**[loadTab](MobileCRM.UI.EntityForm.loadTab)** | [v10.1] (Re)loads the tab of the passed name.
**[maximizeView](MobileCRM.UI.EntityForm.maximizeView)** | [v8.1] Makes the passed view maximized/restored.
**[onCanExecuteCommand](MobileCRM.UI.EntityForm.onCanExecuteCommand)** | Binds or unbinds the handler called when the EntityForm needs to find out whether the command can be executed (is enabled).
**[onChange](MobileCRM.UI.EntityForm.onChange)** | Binds or unbinds the handler for onChange event on EntityForm.
**[onCommand](MobileCRM.UI.EntityForm.onCommand)** | Binds or unbinds the handler for EntityForm command.
**[onItemChange](MobileCRM.UI.EntityForm.onItemChange)** | [v11.2] Binds or unbinds the handler for specific item change event on EntityForm.
**[onPostSave](MobileCRM.UI.EntityForm.onPostSave)** | [v8.2] Binds or unbinds the handler for onPostSave event on EntityForm.
**[onProcessLoaded](MobileCRM.UI.EntityForm.onProcessLoaded)** | Binds or unbinds the handler for onProcessLoaded event on EntityForm.
**[onSave](MobileCRM.UI.EntityForm.onSave)** | Binds or unbinds the handler for onSave event on EntityForm.
**[onSelectedViewChanged](MobileCRM.UI.EntityForm.onSelectedViewChanged)** | [v9.3] Binds or unbinds the handler for onSelectedViewChanged event on EntityForm.
**[openSalesEntityDetail](MobileCRM.UI.EntityForm.openSalesEntityDetail)** | [v8.2] Shows an entity edit dialog.
**[refreshForm](MobileCRM.UI.EntityForm.refreshForm)** | Reloads the form&apos;s edit state.
**[requestObject](MobileCRM.UI.EntityForm.requestObject)** | Requests the managed EntityForm object.
**[save](MobileCRM.UI.EntityForm.save)** | [v9.0]Saves the form entity and its children and refreshes the form.
**[saveAndClose](MobileCRM.UI.EntityForm.saveAndClose)** | Saves edited entity and closes the form.
**[selectTabEx](MobileCRM.UI.EntityForm.selectTabEx)** | [v8.0] Selects the form tab by its name.
**[setFieldValue](MobileCRM.UI.EntityForm.setFieldValue)** | [v18.0] Sets the field value on entity record shown on this EntityForm.
**[setFieldValues](MobileCRM.UI.EntityForm.setFieldValues)** | [v18.0] Sets several field values on entity record loaded on this EntityForm.
**[setFileFieldContent](MobileCRM.UI.EntityForm.setFileFieldContent)** | [v18.2] Sets the file field content and file name on entity record shown on this EntityForm.
**[showPleaseWait](MobileCRM.UI.EntityForm.showPleaseWait)** | Shows a please wait message, disabling the form except for the close command.
**[tryEnterUiTransaction](MobileCRM.UI.EntityForm.tryEnterUiTransaction)** | [v18.0] Provides means to control concurrent access to data by form logic and background sync. This method obtains a clearance to perform data manipulation. The clearance will be obtained when background sync is not running, or form sync behavior is configured as 'No action'. If background sync is running and form sync behavior is configured to 'Block save during sync' or 'Block save during sync and prevent sync while form is open'", the clearance is not obtained. Each obtained clearance must be dutifully released using leaveUiTransaction(). It is possible to call this method multiple times, but each call reserves its own internal clearance, so there must be the same number of calls to leaveUiTransaction to properly release clearance and allow background sync.
### Objects

**Objects** | Description
---|---
**[DetailCollection](MobileCRM.UI.EntityForm.DetailCollection)** | Provides functions accessing the collection of the sales entity details (e.g. Order details)
