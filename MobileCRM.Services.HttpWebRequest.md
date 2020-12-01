# MobileCRM.Services.HttpWebRequest Object

[v11.0] Instance of http web request.

### Properties

**Property** | **Type** | Description
---|---|---
**userName** | **String** | The authentication user name.
**password** | **String** | The authentication password.
**method** | **String** | The http method to use for the request (e.g. "POST", "GET", "PUT").
**headers** | **Object** | An object of additional header key/value pairs to send along with requests using the HttpWebRequest.
**contentType** | **String** | The htt request data content type.
**allowRedirect** | **Boolean** | The http allows servers to redirect a client request to a different location.
**responseEncoding** | **String** | The http web response encoding type. (default: UTF-8), e.g. Base64, ASCII, UTF-8, Binary in case of blob.
**responseType** | **String** | The HttpWebResponse content type.
### Methods

**Method** | Description
---|---
**[send](MobileCRM.Services.HttpWebRequest.send)** | [v11.0] Allow to send http web request against an HTTP server.
**[sendAsync](MobileCRM.Services.HttpWebRequest.sendAsync)** | [v13.3] Allow to send http web request against an HTTP server.
**[setBody](MobileCRM.Services.HttpWebRequest.setBody)** | [v11.0] Set content body of http web request.
**[setCredentials](MobileCRM.Services.HttpWebRequest.setCredentials)** | [v10.4] Set Network credentials information.
**[setResponseEncoding](MobileCRM.Services.HttpWebRequest.setResponseEncoding)** | [v11.0] Set encoding for content type of http web response.
