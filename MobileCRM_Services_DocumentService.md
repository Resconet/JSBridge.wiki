# MobileCRM.Services.DocumentService Object

[v8.1] Represents a service for acquiring the documents.

### Properties

**Property** | **Type** | Description
---|---|---
**maxImageSize** | **Number** | Gets or sets the maximum captured image size. If captured image size is greater, the image is resized to specified maximum size.
**recordQuality** | **Number** | Gets or sets the record quality for audio/video recordings.
**allowChooseVideo** | **Boolean** | Indicates whether the video files should be included into the image picker when selecting the photos. The default is true.
**allowMultipleFiles** | **Boolean** | Indicates whether to allow multiple files for DocumentActions SelectPhoto and SelectFile.[Not implemented on iOS.]
**allowCancelHandler** | **Boolean** | Indicates whether to allow handling of cancel event. Callback will pass the null argument in this case.
### Methods

**Method** | Description
---|---
**[capturePhoto](DocumentService_capturePhoto)** | Asks the user to capture a photo and calls the async callback with file info.
**[pasteFile](DocumentService_pasteFile)** | Takes the file from clipboard and calls the async callback with file info.
**[print](DocumentService_print)** | [v9.1] Prints the document defined by file path.
**[recordAudio](DocumentService_recordAudio)** | Asks the user to record an audio note and calls the async callback with file info.
**[recordVideo](DocumentService_recordVideo)** | Asks the user to record an video and calls the async callback with file info.
**resizeImage** | [v11.1] Resize image defined by file path.
**saveFileDialog** | [v11.2] Ask to user to choose a location and saves the passed data as a file at that location.
**[selectFile](DocumentService_selectFile)** | Asks the user to choose a file and calls the async callback with file info.
**selectMultiplePhotos** | [v11.2.3] Asks the user to choose multiple photos and calls the async callback with linked list of file infos (see <see cref="MobileCRM.Services.FileInfo">FileInfo.nextInfo</see>).
**[selectPhoto](DocumentService_selectPhoto)** | Asks the user to choose a media (image, video, depending on the value of allowChooseVideo property) and calls the async callback with file info.
