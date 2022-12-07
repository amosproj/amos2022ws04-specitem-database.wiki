# REST API

Allowed HTTP methods:

- GET
- POST
- DELETE (not implemented yet)
- PUT (not implemented yet)

## GET

|Path|Example|Description|
|---|---|---|
|`/get/{id}`|`/get/id2`|Retrieving a specific SpecItem by ID. Status code `200` will be sent back if the SpecItem was found. Status code `404` will be sent back if the SpecItem couldn't be found.|
|`/get/all`|`/get/all` or `/get/all?page={page}`|Retrieving all SpecItems. Amount of returned SpecItem is limited by `page`. The default value for `page` is 1. The maximum value is 50. SpecItems are sorted by the SpecItem's attribute `shortName` in ascending order. Status code `200` will be sent back in case of a successful fetch. If not, status code `404` will be sent back.|

## POST

|Path|Example|Description|
|---|---|---|
|`/upload/{file_name}`|`/upload/testFile.txt`|Uploading files containing a commit message along with SpecItems. The file extension for `file_name` is `.txt`. A multipart request is expected with the corresponding request parameter `file`. Status code `500`will be sent back in case of an internal server error. Status code `400` will be sent back if the document cannot be stored to the database (probably wrong file format or wrong content format). Status code `201` will be sent back if the the upload was successful.