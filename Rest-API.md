# REST API

Non-production usage:

```
localhost:8080/insert_your_desired_path_here
```

Allowed HTTP methods:

- GET
- POST
- DELETE (not implemented yet)
- PUT (not implemented yet)

## GET

|Path|Example|Description|
|---|---|---|
|`/get/{id}`|`/get/id2`|Retrieving a specific SpecItem by ID. Status code `200` will be sent back if the SpecItem was found. Status code `404` will be sent back if the SpecItem couldn't be found.|
|`/get/all` or `/get/all?page=20|`/get/all` or `/get/all?page={page}`|Retrieving all SpecItems. Amount of returned SpecItem is limited by `page`. The default value for `page` is 1. The maximum value is 50. SpecItems are sorted by the SpecItem's attribute `shortName` in ascending order. Status code `200` will be sent back in case of a successful fetch. If not, status code `404` will be sent back.|
|`/get/history/{id}`|`/get/history/id2`|Retrieving the all versions of a SpecItem by the given ID. Status code `200` will be sent back if the SpecItem (and its versions, if any) is found. If not, status code `404` will be sent back (**bug?**).|
|`/get/?cont={search_pattern}` or `/get/?cont={search_pattern}&page={page}`|`/get/?cont=search+pattern` or `/get/?cont=search+pattern&page=1`|Retrieving SpecItems according to the search pattern. The default value for `page` is 1. The maximum value is 50. Status code `200` will be returned if the fetch was successful. If not, status code `404` will be returned (**bug?**).|
|`/pageNumber`|`/pageNumber`|Retrieving the maximum number of pages to display all SpecItems stored in the database. The maximum value is 50. Staus code `200` will be sent back if the fetch was successful.|

## POST

|Path|Example|Description|
|---|---|---|
|`/upload/{file_name}`|`/upload/testFile.txt`|Uploading files containing a commit message along with SpecItems. The file extension for `file_name` is `.txt`. A multipart request is expected with the corresponding request parameter `file`. Status code `201` will be sent back if the upload was successful. Status code `400` will be sent back if the document cannot be stored to the database (probably wrong file format or wrong content format). Status code `500` will be sent back in case of an internal server error.