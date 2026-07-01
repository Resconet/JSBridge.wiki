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
**[addItemToGrid](MobileCRM.UI._DetailView.addItemToGrid)** | [since 13.1] Add detail item to desired position in to grid.
**[executeItemAction](MobileCRM.UI._DetailView.executeItemAction)** | [v19.1] Executes the detail item specific action, e.g. scan barcode.
**[filterStringListOptions](MobileCRM.UI._DetailView.filterStringListOptions)** | [v18.1] Filters allowed StringList options in <see cref="MobileCRM.UI.DetailViewItems.Item">MobileCRM.UI.DetailViewItems.LinkItem</see>.
**[getItemByName](MobileCRM.UI._DetailView.getItemByName)** | Returns the <see cref="MobileCRM.UI._DetailItem">MobileCRM.UI._DetailItem</see> with specified name or "null".
**[getItemContentAsync](MobileCRM.UI._DetailView.getItemContentAsync)** | [v19.1] Gets the content of detail item as string, e.g. base64 encoded binary data of image item.
**[getItemIndex](MobileCRM.UI._DetailView.getItemIndex)** | Returns index of <see cref="MobileCRM.UI._DetailItem">MobileCRM.UI._DetailItem</see> with specified name or -1.
**[insertItem](MobileCRM.UI._DetailView.insertItem)** | [v8.0] Inserts the <see cref="MobileCRM.UI.DetailViewItems.Item">MobileCRM.UI.DetailViewItems.Item</see> into this detailed view.
**[insertItems](MobileCRM.UI._DetailView.insertItems)** | [v8.0] Inserts the <see cref="MobileCRM.UI.DetailViewItems.Item">MobileCRM.UI.DetailViewItems.Item</see> into this detailed view.
**[registerClickHandler](MobileCRM.UI._DetailView.registerClickHandler)** | [v8.0] Installs the handler which has to be called when user clicks on the link item.
**[removeItem](MobileCRM.UI._DetailView.removeItem)** | [v8.0] Removes the item from this detailed view.
**[removeItems](MobileCRM.UI._DetailView.removeItems)** | [v8.0] Removes all items from this detailed view.
**[startEditItem](MobileCRM.UI._DetailView.startEditItem)** | [v9.2] Starts editing the detail item and sets the focus on it.
**[updateComboItemDataSource](MobileCRM.UI._DetailView.updateComboItemDataSource)** | [v9.1] Changes the data source for CombobBoxitem <see cref="MobileCRM.UI.DetailViewItems.Item">MobileCRM.UI.DetailViewItems.ComboBoxItem</see>.
**[updateLinkItemViews](MobileCRM.UI._DetailView.updateLinkItemViews)** | [v10.1] Changes the <see cref="MobileCRM.UI.DetailViewItems.ComboBoxItem">ComboBoxItem</see> views and/or filters.
