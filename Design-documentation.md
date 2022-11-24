# Backend
## SpringApplication class
This is the main class of this application. To run the server, this main class needs to be run.
## Controller class
The Controller class provides the frontend REST API, with which it receives HTTP Request on port 8080 and calls methods from the Service classes to process them. The allowed HTTP-Methods are GET,POST,PUT,DELETE.
###  Uploading document: 
> POST -> /upload/{document_name} 
* saves or updates the text file in the request's body as a document and its related SpecItem. 
* expects a multipart request and the text file with RequestParam "file"
* sends status code 201 and success message back if successful
* sends status code 400 back if the text file's format is not correct

## Importer classes

## Service classes
Here the applications and business logics are implemented.
### SpecItemService
`void savesDocument(String filename)`
save or update a document in database
### FileStorageService
`void storeFile(MultipartFile file, String filename)`
save a multipart file in /src/main/resources/tmp

## Models
The models are objects that are to be stored in database.
* Specitem: This is the main objects that we want to store.
* Document: A document contains many specitems and user updates or add new specitems through it
* Commit: contains commit information and allows versioning mechanism 

## Repositories
Repositories serve as connector to the database and provide developers ways to query and save data. There is one repo for each model.
