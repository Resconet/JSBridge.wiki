# MobileCRM.Services.DocumentService Object

[v8.1] Represents a service for acquiring the documents.

### Properties

**Property** | **Type** | Description
---|---|---
**maxImageSize** | **String** | Gets or sets the maximum captured image size. If captured image size is greater, the image is resized to specified maximum size [640x480,1024x768,1600x1200,2048x1536,2592x1936 ].
**maxUploadImageSize** | **String** | Gets or sets the maximum uploaded image size. If uploaded image size is greater then image is resized to specified maximum size [640x480,1024x768,1600x1200,2048x1536,2592x1936 ].
**recordQuality** | **String** | Gets or sets the record quality for audio/video recordings [Low, Medium, High].
**allowChooseVideo** | **Boolean** | Indicates whether the video files should be included into the image picker when selecting the photos. The default is true.
**allowMultipleFiles** | **Boolean** | Indicates whether to allow multiple files for DocumentActions SelectPhoto and SelectFile.[Not implemented on iOS.]
**allowCancelHandler** | **Boolean** | Indicates whether to allow handling of cancel event. Callback will pass the null argument in this case.
### Methods

**Method** | Description
---|---
**[capturePhoto](MobileCRM.Services.DocumentService.capturePhoto)** | Asks the user to capture a photo and calls the async callback with file info.
**[loadFrom](MobileCRM.Services.DocumentService.loadFrom)** | [13.3.4]Asks the user to choose a file and calls the async callback with file info.
**[loadFromMultiple](MobileCRM.Services.DocumentService.loadFromMultiple)** | [13.3.4]Asks the user to choose a multiple files and calls the async callback with file info.
**[pasteFile](MobileCRM.Services.DocumentService.pasteFile)** | Takes the file from clipboard and calls the async callback with file info.
**[print](MobileCRM.Services.DocumentService.print)** | [v9.1] Prints the document defined by file path.
**[recordAudio](MobileCRM.Services.DocumentService.recordAudio)** | Asks the user to record an audio note and calls the async callback with file info.
**[recordVideo](MobileCRM.Services.DocumentService.recordVideo)** | Asks the user to record an video and calls the async callback with file info.
**[resizeImage](MobileCRM.Services.DocumentService.resizeImage)** | [v11.1] Resize image defined by file path.
**[saveFileDialog](MobileCRM.Services.DocumentService.saveFileDialog)** | [v11.2] Ask to user to choose a location and saves the passed data as a file at that location.
**[selectFile](MobileCRM.Services.DocumentService.selectFile)** | Asks the user to choose a file and calls the async callback with file info.
**[selectMultipleFiles](MobileCRM.Services.DocumentService.selectMultipleFiles)** | [v14.2.0] Asks the user to choose multiple files and calls the async callback with linked list of file infos (see <see cref="MobileCRM.Services.FileInfo">FileInfo.nextInfo</see>).
**[selectMultiplePhotos](MobileCRM.Services.DocumentService.selectMultiplePhotos)** | [v11.2.3] Asks the user to choose multiple photos and calls the async callback with linked list of file infos (see <see cref="MobileCRM.Services.FileInfo">FileInfo.nextInfo</see>).
**[selectPhoto](MobileCRM.Services.DocumentService.selectPhoto)** | Asks the user to choose a media (image, video, depending on the value of allowChooseVideo property) and calls the async callback with file info.
