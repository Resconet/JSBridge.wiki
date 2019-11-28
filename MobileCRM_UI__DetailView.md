# MobileCRM.UI._DetailView Object

Represents the Javascript equivalent of detail view with set of items responsible for fields editing.

### Properties

**Property** | **Type** | Description
---|---|---
**isDirty** | **Boolean** | Indicates whether the value of an item has been modified.
**isEnabled** | **Boolean** | Gets or sets whether the all items are enabled or disabled.
**isVisible** | **Boolean** | Gets or sets whether the view is visible.
**items** | **Array** | An array of <see cref="MobileCRM.UI._DetailItem">MobileCRM.UI._DetailItem</see> objects
**name** | **String** | Gets the name of the view
### Methods

**Method** | Description
---|---
**[getItemByName](_DetailView_getItemByName)** | Returns the <see cref="MobileCRM.UI._DetailItem">MobileCRM.UI._DetailItem</see> with specified name or "null".
**getItemIndex** | Returns index of <see cref="MobileCRM.UI._DetailItem">MobileCRM.UI._DetailItem</see> with specified name or -1.
**[insertItem](_DetailView_insertItem)** | [v8.0] Inserts the <see cref="MobileCRM.UI.DetailViewItems.Item">MobileCRM.UI.DetailViewItems.Item</see> into this detailed view.
**insertItems** | [v8.0] Inserts the <see cref="MobileCRM.UI.DetailViewItems.Item">MobileCRM.UI.DetailViewItems.Item</see> into this detailed view.
**[registerClickHandler](_DetailView_registerClickHandler)** | [v8.0] Installs the handler which has to be called when user clicks on the link item.
**[removeItem](_DetailView_removeItem)** | [v8.0] Removes the item from this detailed view.
**[removeItems](_DetailView_removeItems)** | [v8.0] Removes all items from this detailed view.
**[startEditItem](_DetailView_startEditItem)** | [v9.2] Starts editing the detail item and sets the focus on it.
**[updateComboItemDataSource](_DetailView_updateComboItemDataSource)** | [v9.1] Changes the data source for CombobBoxitem <see cref="MobileCRM.UI.DetailViewItems.Item">MobileCRM.UI.DetailViewItems.ComboBoxItem</see>.
**[updateLinkItemViews](_DetailView_updateLinkItemViews)** | [v10.1] Changes the <see cref="MobileCRM.UI.DetailViewItems.ComboBoxItem">ComboBoxItem</see> views and/or filters.
