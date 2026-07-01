# MobileCRM.Application Object

Encapsulates the application-related functionality.

### Properties

**Property** | **Type** | Description
---|---|---
### Functions

**Function** | Description
---|---
**[checkUserRoles](MobileCRM.Application.checkUserRoles)** | Checks whether the current user is member of the passed roles. Role can be either the Guid (aeb33d0f-89b4-e111-9c9a-00155d0b710a) or the role Name.
**[createDirectory](MobileCRM.Application.createDirectory)** | Asynchronously creates the directory in the application local data.
**[createDirectoryAsync](MobileCRM.Application.createDirectoryAsync)** | Asynchronously creates the directory in the application local data.
**[deleteDirectory](MobileCRM.Application.deleteDirectory)** | Asynchronously deletes the empty directory from the application local data.
**[deleteDirectoryAsync](MobileCRM.Application.deleteDirectoryAsync)** | Asynchronously deletes the empty directory from the application local data.
**[deleteFile](MobileCRM.Application.deleteFile)** | Asynchronously deletes the file from the application local data.
**[deleteFileAsync](MobileCRM.Application.deleteFileAsync)** | Asynchronously deletes the file from the application local data.
**[directoryExists](MobileCRM.Application.directoryExists)** | Checks whether the directory with given path exists in the application local data.
**[directoryExistsAsync](MobileCRM.Application.directoryExistsAsync)** | Checks whether the directory with given path exists in the application local data.
**[fileExists](MobileCRM.Application.fileExists)** | Checks whether the file with given path exists in application local data.
**[fileExistsAsync](MobileCRM.Application.fileExistsAsync)** | Checks whether the file with given path exists in application local data.
**[getAccessToken](MobileCRM.Application.getAccessToken)** | [v12.3]Asynchronously gets the access token for the specified resource URL (limited to Microsoft environment without MSAL).
**[getAppColor](MobileCRM.Application.getAppColor)** | Gets the customized color by its name.
**[getAppImage](MobileCRM.Application.getAppImage)** | Gets the colorized application image. It is taken either from customization package or from application bundle.
**[getDirectories](MobileCRM.Application.getDirectories)** | Asynchronously gets the list of directories from the application local data.
**[getDirectoriesAsync](MobileCRM.Application.getDirectoriesAsync)** | Asynchronously gets the list of directories from the application local data.
**[getFiles](MobileCRM.Application.getFiles)** | Asynchronously gets the list of files from the application local data.
**[getFilesAsync](MobileCRM.Application.getFilesAsync)** | Asynchronously gets the list of files from the application local data.
**[getLastSignificantTimeChange](MobileCRM.Application.getLastSignificantTimeChange)** | [v13.3.1] Gets the last detected time change.
**[moveFile](MobileCRM.Application.moveFile)** | Asynchronously moves the application local file to another location.
**[moveFileAsync](MobileCRM.Application.moveFileAsync)** | Asynchronously moves the application local file to another location.
**[onSyncFinished](MobileCRM.Application.onSyncFinished)** | [v8.1] Binds the new handler to the synchronization finish event.
**[readFile](MobileCRM.Application.readFile)** | Reads the file from the application local data and asynchronously gets its content.
**[readFileAsBase64](MobileCRM.Application.readFileAsBase64)** | Reads the file from the application local data and asynchronously gets its base64-encoded content.
**[readFileAsync](MobileCRM.Application.readFileAsync)** | [v15.3] Reads the file from the application local data and asynchronously gets its content.
**[setAppColors](MobileCRM.Application.setAppColors)** | [v11.2] Sets the application colors.
**[showAppLogin](MobileCRM.Application.showAppLogin)** | Causes that the password is forgotten and user is required to type it again to make the app running.
**[showSetup](MobileCRM.Application.showSetup)** | Closes all forms and shows the setup screen.
**[startSmartSync](MobileCRM.Application.startSmartSync)** | 
**[synchronize](MobileCRM.Application.synchronize)** | Starts background/foreground sync if not synchronized or the last sync was before desired limit.
**[synchronizeOnForeground](MobileCRM.Application.synchronizeOnForeground)** | [v8.1] Starts the synchronization on foreground (closes all form if possible and showing the standard progress).
**[writeFile](MobileCRM.Application.writeFile)** | Asynchronously writes the text into the file from the application local data.
**[writeFileAsync](MobileCRM.Application.writeFileAsync)** | [v15.3] Asynchronously writes data into the file from the application local data.
**[writeFileFromBase64](MobileCRM.Application.writeFileFromBase64)** | Asynchronously writes the base64-encoded data into the application local storage file.
**[writeFileWithEncoding](MobileCRM.Application.writeFileWithEncoding)** | [v9.0.2] Asynchronously writes the text into the file from the application local data.
