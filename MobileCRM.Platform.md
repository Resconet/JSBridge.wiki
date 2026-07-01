# MobileCRM.Platform Object

Represents object for querying platform specific information and executing platform integrated actions.

### Properties

**Property** | **Type** | Description
---|---|---
**capabilities** | **Number** | Gets the mask of capability flags supported by this device (MakePhoneCalls=1; HasMapView=2).
**deviceIdentifier** | **String** | Gets the unique identifier of this device.
**screenWidth** | **Number** | Gets the current screen width in pixels.
**screenHeight** | **Number** | Gets the current screen width in pixels.
**screenDensity** | **Number** | Gets the screen density (DPI).
**isMultiPanel** | **Boolean** | Gets whether the device has tablet or phone UI.
**customImagePath** | **String** | Gets or sets the custom image path that comes from customization.
### Functions

**Function** | Description
---|---
**[email](MobileCRM.Platform.email)** | [v8.1] Opens the platform-specific e-mail message form with pre-filled data.
**[emailWithAttachments](MobileCRM.Platform.emailWithAttachments)** | [v9.1] Sends a list of files (full paths or IReferences to blobs) as email attachments.
**[getDeviceInfo](MobileCRM.Platform.getDeviceInfo)** | Gets the device information.
**[getLocation](MobileCRM.Platform.getLocation)** | Gets current geo-location from platform-specific location service.
**[getLocationAsync](MobileCRM.Platform.getLocationAsync)** | Gets current geo-location from platform-specific location service.
**[getNetworkInfo](MobileCRM.Platform.getNetworkInfo)** | [v11.2] Gets network information.
**[getURL](MobileCRM.Platform.getURL)** | Gets the full URL of currently loaded HTML document.
**[makeCall](MobileCRM.Platform.makeCall)** | [v8.0] Opens the platform-specific call application with specified phone number.
**[navigateTo](MobileCRM.Platform.navigateTo)** | Execute the navigateTo function based on the latitude and longitude.
**[openDocument](MobileCRM.Platform.openDocument)** | [v8.1] Opens specified document in associated program.
**[openUrl](MobileCRM.Platform.openUrl)** | Open url in external browser.
**[preventBackButton](MobileCRM.Platform.preventBackButton)** | Prevents application to close when HW back button is pressed and installs handler which is called instead.
**[requestObject](MobileCRM.Platform.requestObject)** | Requests the managed Platform object.
**[scanBarCode](MobileCRM.Platform.scanBarCode)** | Activates the bar-code scanning.
**[scanBarCodeRequiredLength](MobileCRM.Platform.scanBarCodeRequiredLength)** | Activates the bar-code scanning.
**[sendEmail](MobileCRM.Platform.sendEmail)** | [v15.0] Opens the platform-specific e-mail message form with pre-filled data.
**[sendSMS](MobileCRM.Platform.sendSMS)** | [v11.2.3] Opens the platform-specific sms application with specified phone number and pre-fill text.
**[showAlert](MobileCRM.Platform.showAlert)** | Shows a platform-specific alert window with specified text and buttons. Resolves to the pressed button name.
**[showToast](MobileCRM.Platform.showToast)** | Shows a platform-specific toast window over the app window which is dismissed after a few seconds.
**[watchLocationUpdates](MobileCRM.Platform.watchLocationUpdates)** | [v18.2] Registers or unregisters a handler for location updates.
