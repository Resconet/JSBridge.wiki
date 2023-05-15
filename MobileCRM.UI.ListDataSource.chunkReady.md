This method has to be called from within the &quot;loadNextChunk&quot; routine when it loads chunk (array) of <see cref="MobileCRM.DynamicEntity">DynamicEntities</see>.

Data source enumeration ends when the chunkReady method is called with empty array (no more records are available).

## Arguments

**Argument** | **Type** | Description
---|---|---
**entities** | **Array[MobileCRM.DynamicEntity]** | A chunk (array) of <see cref="MobileCRM.DynamicEntity">DynamicEntities</see> that has to be passed back to the native code to fill in to the list view.
