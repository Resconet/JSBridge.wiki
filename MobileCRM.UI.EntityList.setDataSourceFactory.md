[v11.0.2] Sets the entity list data source replacement factory.

<p>Data source must be set during the document load stage and must not be delayed.</p><p>It is used only if the entity view iFrame is marked as data source provider in Woodford.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**dataSourceFactory** | **Function** | A function that returns an object implementing the <see cref="MobileCRM.UI.ListDataSource">DynamicEntity list loading routine</see>.
