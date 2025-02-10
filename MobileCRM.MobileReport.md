# MobileCRM.MobileReport Object

Provides a functionality of mobile reporting.

### Properties

**Property** | **Type** | Description
---|---|---
### Functions

**Function** | Description
---|---
**[GenerateReportRequest](MobileCRM.MobileReport.GenerateReportRequest)** | [v18.0] The request class specifying behavior of MobileCRM.MobileReport.generateReportAsync function.
**[GenerateReportResult](MobileCRM.MobileReport.GenerateReportResult)** | [v18.0] The result class for MobileCRM.MobileReport.generateReportAsync function.
**[generateReportAsync](MobileCRM.MobileReport.generateReportAsync)** | [v18.0] Generates the mobile report based on provided request parameters. The generated report will be saved to file system or attached to a record.
**[runReport](MobileCRM.MobileReport.runReport)** | [v9.1] Deprecated: please use MobileCRM.MobileReport.generateReportAsync instead. Executes the mobile reporting request which produces the mobile report document of given format.
**[runReportAsync](MobileCRM.MobileReport.runReportAsync)** | [v9.1] Deprecated: please use MobileCRM.MobileReport.generateReportAsync instead. Executes the mobile reporting request which produces the mobile report document of given format.
**[showForm](MobileCRM.MobileReport.showForm)** | [v10.1] Shows new MobileReport form. Source for the report can be defined either as list of <see cref="MobileCRM.Reference">MobileCRM.Reference</see> objects or as FetchXML query.
**[showFormWithConfiguration](MobileCRM.MobileReport.showFormWithConfiguration)** | [v16.0] Shows new MobileReport form. Source for the report can be defined either as list of <see cref="MobileCRM.Reference">MobileCRM.Reference</see> objects or as FetchXML query.
