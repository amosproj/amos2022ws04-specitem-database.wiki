# REST API

Non-production usage:

```
localhost:8080/insert_your_desired_path_here
```

Allowed HTTP methods:

- GET
- POST
- DELETE

## GET

|Path|Example|Description|
|---|---|---|
|`/get/{id}`|`/get/id2`|Retrieving a specific SpecItem by ID. Status code `200` will be sent back if the SpecItem was found. Status code `404` will be sent back if the SpecItem couldn't be found.|
|`/get/all` or `/get/all?page=20|`/get/all` or `/get/all?page={page}`|Retrieving all SpecItems. Amount of returned SpecItem is limited by `page`. The default value for `page` is 1. The maximum value is 50. SpecItems are sorted by the SpecItem's attribute `shortName` in ascending order. Status code `200` will be sent back in case of a successful fetch. If not, status code `404` will be sent back.|
|`/get/history/{id}`|`/get/history/id2`|Retrieving the all versions of a SpecItem by the given ID. Status code `200` will be sent back if the SpecItem (and its versions, if any) is found. If not, status code `404` will be sent back.|
|`/get/cont:{search_pattern}` or `/get/cont:{search_pattern}?page={page}`|`/get/cont:search+pattern` or `/get/cont:search+pattern?page=1`|Retrieving SpecItems according to the search pattern. The default value for `page` is 1. The maximum value is 50. Status code `200` will be returned if the fetch was successful. If not, status code `404` will be returned.|
|`/get/cont:{search_pattern}/id:{ID}`|`/get/cont:search/id:ID1`| Filtering the versions of a SpecItems with the given search pattern in `content`. Status code `404` is returned if the fetch is not successful| 
|`/pageNumber`|`/pageNumber`|Retrieving the maximum number of pages to display all SpecItems stored in the database. Staus code `200` will be sent back if the fetch was successful.|
|`get/pageNumber/{specitem}`|`get/pageNumber/ID3`|Returns the of page in which the SpecItem is stored in the database. Staus code `200` will be sent back if the fetch was successful.|
|`/compare/{id}?old={old_timestamp}&new={new_timestamp}`|`/compare/ID1?old=2020-09-13 12:00:00&new=2021-03-10 13:30:00`|Comparing two versions of a specitem. The timestamp of each version must follow this format `yyyy-MM-dd HH:mm:ss`. If the versions of the specified specitem is not in the database (or the timestamps are incorrect), the server will return status code 400 back. If successful, a list of JSON objects will be returned. Each JSON object represents a column of the specitem where the contents are different and that object contains the following properties: field (column name), old(content of the first version's column) and new(content of the second version's column). Status code `400` is returned if there is no such SpecItem.|
|`compare/markup/{id}?old={old_timestamp}&new={new_timestamp}`|`/compare/markup/ID1?old=2020-09-13 12:00:00&new=2021-03-10 13:30:00`|Same as above, but instead of returning both the old and new versions, it returns the text in which the changes are marked. Status code `400` is returned if there is no such SpecItem.|

## POST

|Path|Example|Description|
|---|---|---|
|`/upload/{file_name}`|`/upload/testFile.txt`|Uploading files containing a commit message along with SpecItems. The file extension for `file_name` is `.txt`. A multipart request is expected with the corresponding request parameter `file`. Status code `201` will be sent back if the upload was successful. Status code `400` will be sent back if the document cannot be stored to the database (probably wrong file format or wrong content format). Status code `500` will be sent back in case of an internal server error.|
|`/post/tags`|`/post/tags`|Updating the tags of a specitem. The user needs to pack a JSON-object of the mentioned specitem with the updated tags (with parameter `tagList`) in the request body. The list of tags is a string separated by comma. Each tag has the form `{key}:{value}`|

## DELETE

|Path|Example|Description|
|---|---|---|
|`/delete/{id}`|`/delete/ID22`|Deleting a SpecItem from the database. Status code `400` is returned if there is no such SpecItem.|
