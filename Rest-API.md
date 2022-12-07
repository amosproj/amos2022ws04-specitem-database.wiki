# REST API

Allowed HTTP methods:

- GET
- POST
- DELETE
- PUT

## POST

|Path|Example|Description|
|---|---|---|
|`/upload/{file_name}`|`/upload/testFile.txt`|Uploads files containing a commit message along with several SpecItems. The file extension for `file_name` is `.txt`.|

###  Uploading document: 
> POST -> /upload/{document_name} 
* saves the text file in the request's body as a document and its related SpecItem. 
* expects a multipart request and the text file with RequestParam "file"
* sends status code 201 and success message back if successful
* sends status code 400 back if the text file's format is not correct