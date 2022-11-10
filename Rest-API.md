###  Uploading document: 
> POST -> /upload/{document_name} 
* saves the plain text in the request's body as a document and its relating SpecItem. 
* sends status code 201 and success message back if successful
* sends status code 400 back if the text file's format is not correct