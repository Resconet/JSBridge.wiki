# MobileCRM.FetchXml.Fetch Object

Represents a FetchXml query object.

### Properties

**Property** | **Type** | Description
---|---|---
**aggregate** | **Boolean** | Indicates whether the fetch is aggregated.
**count** | **int** | the maximum number of records to retrieve.
**entity** | **MobileCRM.FetchXml.Entity** | An entity object.
**page** | **int** | 1-based index of the data page to retrieve.
**distinct** | **Boolean** | Whether to return only distinct (different) values.
### Methods

**Method** | Description
---|---
**[constructor](MobileCRM.FetchXml.Fetch.constructor)** | Constructs an instance of <see cref="MobileCRM.FetchXml.Fetch">MobileCRM.FetchXml.Fetch</see> object.
**[execute](MobileCRM.FetchXml.Fetch.execute)** | Performs the asynchronous CRM Fetch request.
**[executeAsync](MobileCRM.FetchXml.Fetch.executeAsync)** | Performs the asynchronous CRM Fetch request.
**[executeOffline](MobileCRM.FetchXml.Fetch.executeOffline)** | [v8.0] Performs the offline CRM Fetch request regardless of the app online/offline mode.
**[executeOnline](MobileCRM.FetchXml.Fetch.executeOnline)** | [v8.0] Performs the online CRM Fetch request regardless of the app online/offline mode.
**[serializeToXml](MobileCRM.FetchXml.Fetch.serializeToXml)** | [v10.0] Serializes the Fetch object to XML.
**[serializeToXmlAsync](MobileCRM.FetchXml.Fetch.serializeToXmlAsync)** | [v10.0] Serializes the Fetch object to XML.
### Functions

**Function** | Description
---|---
**[deserializeFromXml](MobileCRM.FetchXml.Fetch.deserializeFromXml)** | Deserializes the Fetch object from XML.
**[deserializeFromXmlAsync](MobileCRM.FetchXml.Fetch.deserializeFromXmlAsync)** | Deserializes the Fetch object from XML.
**[executeFromXML](MobileCRM.FetchXml.Fetch.executeFromXML)** | Performs the asynchronous CRM Fetch command.
**[executeFromXmlAsync](MobileCRM.FetchXml.Fetch.executeFromXmlAsync)** | Executes fetch XML asynchronously.
