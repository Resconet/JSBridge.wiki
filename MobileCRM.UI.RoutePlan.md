# MobileCRM.UI.RoutePlan Object

[v14.2] Represents the Javascript equivalent view of RoutePlan form object.

### Properties

**Property** | **Type** | Description
---|---|---
**myRoute** | **DynamicEntity[]** | A list of route entities.
**completedEntities** | **DynamicEntity[]** |  A list of completed entities that are about to be removed from route plan.
**routeEntityName** | **String** | Logical name of the route visit entity.
**routeDay** | **Date** | Currently selected route day.
**isDirty** | **Boolean** | Controls whether the form is dirty and requires save, or whether it can be closed.
### Methods

**Method** | Description
---|---
**[suspendPostSave](MobileCRM.UI.RoutePlan.suspendPostSave)** | Suspends current &quot;onPostSave&quot; operations and allows performing another asynchronous tasks before the form is closed.
**[suspendSave](MobileCRM.UI.RoutePlan.suspendSave)** | Suspends current &quot;onSave&quot; process and allows performing asynchronous tasks to save the data.
### Functions

**Function** | Description
---|---
**[onItemAdded](MobileCRM.UI.RoutePlan.onItemAdded)** | Binds or unbinds the handler for &quot;Item Added&quot; event.
**[onItemCompleted](MobileCRM.UI.RoutePlan.onItemCompleted)** | Binds or unbinds the handler for &quot;Item Completed&quot; event.
**[onItemPostSave](MobileCRM.UI.RoutePlan.onItemPostSave)** | Binds or unbinds the handler for further actions on saved visit entity.
**[onItemRemoved](MobileCRM.UI.RoutePlan.onItemRemoved)** | Binds or unbinds the handler for &quot;Item Removed&quot; event.
**[onItemSave](MobileCRM.UI.RoutePlan.onItemSave)** | Binds or unbinds the handler for validating single visit entity save.
**[onPostSave](MobileCRM.UI.RoutePlan.onPostSave)** | Binds or unbinds the handler for further actions on saved route.
**[onRouteReloaded](MobileCRM.UI.RoutePlan.onRouteReloaded)** | Binds or unbinds the handler called after route is reloaded.
**[onSave](MobileCRM.UI.RoutePlan.onSave)** | Binds or unbinds the handler for route save validation.
**[requestObject](MobileCRM.UI.RoutePlan.requestObject)** | Requests the managed RoutePlan object.
