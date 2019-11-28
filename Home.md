* JavascriptBridgeReference *

The ** MobileCRM ** namespace encapsulates all the functionality of the Resco MobileCRM Javascript Bridge (later JSBridge)# MobileCRM Namespace


**[FetchXml](FetchXml)Contains a set of objects implementing the FetchXML request methods** | Contains a set of objects implementing the FetchXML request methods

**[UI](UI)Contains a set of objects implementing the Javascript equivalent of the MobileCRM application UI components.** | Contains a set of objects implementing the Javascript equivalent of the MobileCRM application UI components.

**[UI.DetailViewItems](UI.DetailViewItems)Contains a set of objects representing particular detail view items.** | Contains a set of objects representing particular detail view items.

**[Services](Services)Contains non-UI classes for accessing documents...** | Contains non-UI classes for accessing documents...

**[Services.Workflow](Services.Workflow)Contains objects accessing the Dynamics 365 workflow.** | Contains objects accessing the Dynamics 365 workflow.

# Properties


**Property** | Description
---|---

**bridge** | Singleton instance of **MobileCRM.Bridge** providing the management of the Javascript / native code cross-calls.

# Objects


**Object** | Descripton
---|---

**[MobileCRM_AboutInfo](MobileCRM_AboutInfo)** | [v8.2] Represents the branding information.

**[MobileCRM_Application](MobileCRM_Application)** | Encapsulates the application-related functionality.

**[MobileCRM_Bridge](MobileCRM_Bridge)** | Provides the management of the Javascript/native code cross-calls. Its only instance <see cref="MobileCRMbridge">MobileCRM.bridge</see> is created immediately after the &quot;JSBridge.js&quot; script is loaded.

**[MobileCRM_Configuration](MobileCRM_Configuration)** | Provides an access to the application configuration.

**[MobileCRM_CultureInfo](MobileCRM_CultureInfo)** | [v10.2] Provides information about current device culture. The information includes the names for the culture, the writing system, the calendar used, and formatting for dates.

**[MobileCRM_DateTimeFormat](MobileCRM_DateTimeFormat)** | [v10.2] Provides culture-specific information about the format of date and time values.

**[MobileCRM_DynamicEntity](MobileCRM_DynamicEntity)** | Represents a CRM entity, with only a subset of properties loaded.

**[MobileCRM_Localization](MobileCRM_Localization)** | A static object with functions allowing to access the localized texts.

**[MobileCRM_ManyToManyReference](MobileCRM_ManyToManyReference)** | A static object with functions managing many to many relations.

**[MobileCRM_MetaEntity](MobileCRM_MetaEntity)** | Represents an entity metadata.

**[MobileCRM_MetaProperty](MobileCRM_MetaProperty)** | Represents a property (CRM field) metadata.

**[MobileCRM_Metadata](MobileCRM_Metadata)** | A static object with functions for accessing the entity metadata store.

**[MobileCRM_MobileReport](MobileCRM_MobileReport)** | Provides a functionality of mobile reporting.

**[MobileCRM_NumberFormat](MobileCRM_NumberFormat)** | [v10.2] Provides culture-specific information for formatting and parsing numeric values.

**[MobileCRM_ObservableObject](MobileCRM_ObservableObject)** | Represents a generic object which is monitoring the changes of its properties.

**[MobileCRM_Platform](MobileCRM_Platform)** | Represents object for querying platform specific information and executing platform integrated actions.

**[MobileCRM_Questionnaire](MobileCRM_Questionnaire)** | Provides a functionality for questionnaires.

**[MobileCRM_Reference](MobileCRM_Reference)** | Represents an entity reference which provides the minimum information about an entity.

**[MobileCRM_Relationship](MobileCRM_Relationship)** | Represents a relationship between two entities.

**[MobileCRM__DeviceInfo](MobileCRM__DeviceInfo)** | Represents the device information.

**[MobileCRM__Settings](MobileCRM__Settings)** | Internal object representing the application settings.

