# MobileCRM.FetchXml.Fetch Object

Represents a FetchXml query object.

### Properties

**Property** | **Type** | Description
---|---|---
**aggregate** | **Boolean** | Indicates whether the fetch is aggregated.
**count** | **int** | the maximum number of records to retrieve.
**entity** | **MobileCRM.FetchXml.Entity** | An entity object.
**page** | **int** | 1-based index of the data page to retrieve.
### Methods

**Method** | Description
---|---
**constructor** | Represents a FetchXml query object.
**[execute](MobileCRM.FetchXml.Fetch.execute)** | Performs the asynchronous CRM Fetch request.
**[executeAsync](MobileCRM.FetchXml.Fetch.executeAsync)** | Performs the asynchronous CRM Fetch request.
**executeOffline** | [v8.0] Performs the offline CRM Fetch request regardless of the app online/offline mode.
**executeOnline** | [v8.0] Performs the online CRM Fetch request regardless of the app online/offline mode.
**serializeToXml** | [v10.0] Serializes the Fetch object to XML.
**serializeToXmlAsync** | [v10.0] Serializes the Fetch object to XML.
### Functions

**Function** | Description
---|---
**[deserializeFromXml](MobileCRM.FetchXml.Fetch.deserializeFromXml)** | Deserializes the Fetch object from XML.
**deserializeFromXmlAsync** | Deserializes the Fetch object from XML.
**[executeFromXML](MobileCRM.FetchXml.Fetch.executeFromXML)** | Performs the asynchronous CRM Fetch command.
