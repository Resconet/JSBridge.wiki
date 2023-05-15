Saves an entity instance to storage.Where the entity is stored is determined by how it was loaded: online / offline.

## Arguments

**Argument** | **Type** | Description
---|---|---
**deletedEntities** | **MobileCRM.DynamicEntity[]** | Array of MobileCRM.DynamicEntity or MobileCRM.Reference what will be deleted.
**sucessCallbacak** | **function(result)** | A callback function for successful asynchronous result.
**failureCallback** | **function(error)** | A callback function for command failure. The <b>error</b> argument will carry the error message.
**online** | **Boolean** | Whether to load and save online or offline. Null for default mode defined by current configuration.
**scope** | |A scope for calling the callbacks; set &quot;null&quot; to call the callbacks in global scope.
