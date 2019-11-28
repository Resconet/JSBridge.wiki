# MobileCRM.Localization Object

A static object with functions allowing to access the localized texts.

### Properties

**Property** | **Type** | Description
---|---|---
### Functions

**Function** | Description
---|---
**[get](Localization_get)** | Gets the display string for the passed id.
**[getComponentLabel](Localization_getComponentLabel)** | Gets the display string for the passed entity and component (view, form) id.
**[getLoadedLangId](Localization_getLoadedLangId)** | Asynchronously gets currently loaded localization language.
**[getPlural](Localization_getPlural)** | Gets the plural version of the display string for the passed id.
**getTextOrDefault** | Gets the display string for the passed id, or the passed default string if a string with the passed id doesn't exists.
**initialize** | Initializes the Localization object.
**initializeAsync** | [v10.0] Initializes the Localization object.
**initializeEx** | [v10.0] Initializes the Localization object.
**makeId** | Creates an absolute id from section and id.
