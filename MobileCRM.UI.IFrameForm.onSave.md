[v10.0] Binds or unbinds the handler for saving content of this iFrame.

<p>Bound handler is called with the IFrameForm object as an argument.</p><p>The IFrameForm context object contains property &quot;errorMessage&quot; that can be used to cancel save with an error.</p><p>Use <see cref="MobileCRM.UI.IFrameForm.suspendSave">suspendSave</see> method to suspend the save process if an asynchronous operation is required.</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function(IFrameForm)** | The handler function that has to be bound or unbound.
**bind** | **Boolean** | Determines whether to bind or unbind the handler.
**scope** | **Object** | The scope for handler calls.
