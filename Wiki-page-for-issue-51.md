# How to test the funcionality

1. Open the file `SpecItemService.java`.
2. Comment out line 106-165. This bean will save 1 `DocumentEntity` including 1 `Commit` and 3 `SpecItem`s into our db.
3. Open the file `SpecitemDatabaseApplication`.
4. Run the application.

# Expected behaviour

1. Open your browser.
2. Follow the URL: `localhost:8080/get/<id>`.
3.