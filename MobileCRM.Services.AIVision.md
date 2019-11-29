# MobileCRM.Services.AIVision Object

[v12.3] Represents a service for AI image recognition.

### Properties

**Property** | **Type** | Description
---|---|---
**action** | **number** | Sets action for AI vision service. Capture photo or Select picture.
**settings** | **Array** | Array sets of json formated prediction key and url.
### Methods

**Method** | Description
---|---
**[recognizeCapturedPhoto](MobileCRM.Services.AIVision.recognizeCapturedPhoto)** | [v12.3] Recognize captured photo using AIVison service.
**[recognizeSelectedPicture](MobileCRM.Services.AIVision.recognizeSelectedPicture)** | [v12.3] Select photo and recognize it with AIVison service.
### Functions

**Function** | Description
---|---
**[create](MobileCRM.Services.AIVision.create)** | [v12.3]Create AIVsion instance using <see cref="MobileCRM.Services.AIVisionSettings">MobileCRM.Services.AIVisionSettings</see> object.
**[createFromEntity](MobileCRM.Services.AIVision.createFromEntity)** | [v12.3]Create AIVsion instance using entity name. The name is used to get settings from Woodford AI Image Recognition configuration.
