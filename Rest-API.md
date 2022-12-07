# REST API

Allowed HTTP methods:

- GET
- POST
- DELETE (not implemented yet)
- PUT (not implemented yet)

## POST

|Path|Example|Description|
|---|---|---|
|`/upload/{file_name}`|`/upload/testFile.txt`|Uploading files containing a commit message along with SpecItems. The file extension for `file_name` is `.txt`. Status code `500`will be sent back in case of an internal server error. Status code `400` will be sent back if the document cannot be stored to the database. Status code `201` will be sent back if the the upload was successful.

###  Uploading document: 
> POST -> /upload/{document_name} 
* saves the text file in the request's body as a document and its related SpecItem. 
* expects a multipart request and the text file with RequestParam "file"
* sends status code 201 and success message back if successful
* sends status code 400 back if the text file's format is not correct