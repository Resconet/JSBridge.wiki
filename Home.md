## What is Resco Mobile CRM
## Platform
Resco Mobile CRM allows you to create **apps** that are connected to cloud services like Microsoft Dynamics365, Salesforce.com or the RescoCloud.
Choose one of the ready to use app-templates for Sales, FieldService, Inspections. Or start from scratch.

## Mobile App
To create an **app** you need to define a data-model, design the UI by combining components and services, configure business logic rules (formulas), optionally add custom html+javascript code.
### Data Model
The app [data-model](https://github.com/Resconet/JSBridge/wiki/Data-Model) is defined through importing the cloud-service structure aka “metadata”. Modern cloud-service is described as a set of entities (objects, roughly equivalent to database tables). 

[Entity](https://github.com/Resconet/JSBridge/wiki/Data-Model#Entity) is a set of [fields](https://github.com/Resconet/JSBridge/wiki/Data-Model#Field), for example: Contact & First-name, Last-name. A special type of entity field, called the [lookup](https://github.com/Resconet/JSBridge/wiki/Data-Model#lookup-reference), represents a relationship between entities, for example Contact’s Parent-customer.

App data-model is created by selecting a subset of cloud metadata (in the future enhanced by adding mobile only entities). 

App contains universal connector allowing to perform read, create, update, delete operations on the cloud-service.

**Universal sync engine** is also available out of the box. It allows a subset of the cloud-service data to be synchronized in local (offline) database. The sync process is extensively configurable. For example, **sync-filters** allow to setup which records of the entities in the app’s data-model should be synced. 

Depending on whether the app accesses the local database or cloud-service directly we talk of **offline**/**online** mode.

### User Interface
App’s user interface is built from **components**, like views, forms, dashboards, maps, calendars. An unlimited number can be created.
The app’s logic can interact with any of the **services** like email, call, scan-barcode, record-audio or acquire GPS.

**Entity view** displays a list of items, each representing a single record of an entity. The view-filter determines which records. Choosing which entity fields are displayed and in which design is determined by the view-row design. Clicking on a view list item opens the default **entity form**.

The purpose of **entity form** is to view&edit a single record. Conceptually it is a combination of sub-components. The main sub-component is the **detail**: a table of controls bound to **entity fields**. App chooses the correct control type (numeric vs checkbox) by the type of the field. The selection, position and design of each control is configurable. The second sub-component is an associated view. This component is an **entity view**, that is pre-filtered by the **relationship** of the form’s entity and the view’s entity. The purpose is to present records related to the form’s record.
The app recognizes **lookup-fields**, and allows the user to navigate to the related record by clicking the lookup-control on the entity-form.

When the app starts the first thing the user sees is the **home menu**. End each item of the menu can open an entity view, form, calendar or dashboard.

## Configuration and Design 
### Woodford
Application configuration and design is performed via the Woodford tool.

### Getting started
To create an app you create a mobile-project. You can create an unlimited number of apps – projects. By associating the project with a user role (profile), the correct app will be available for your users.

The next step is to create the data-model. Woodford connects to the cloud-service and imports the metadata. Simply by selecting which entities and fields you want to have available in the app the data-model is created.

To design the UI components like views, forms and home-menu, simply use the provided designers.

Finally publish the app. The published project is a data-package that the app downloads and reads to configure itself. 

Your users can now download the Resco Mobile CRM, enter your cloud-service login and enjoy the app you have just created.
