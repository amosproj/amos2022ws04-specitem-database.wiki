# How to test the funcionality

1. Open the file `SpecItemService.java`.
2. Comment out line 106-165. This bean will save 1 `DocumentEntity` including 1 `Commit` and 3 `SpecItem`s to our db.
3. Open the file `SpecitemDatabaseApplication`.
4. Run the application.

# Expected behaviour

1. Open your browser.
2. Follow the URL: `localhost:8080/get/<id>` (*NOTE FOR KUBI*: you might change this path name). `<id>`can be "id", "id2" or "id3" as these 3 SpecItems are created by step 2 in the previous section.
3. You should receive a result which looks like this here: 
<img width="615" alt="image" src="https://user-images.githubusercontent.com/58821481/202387064-9de1d236-3261-4f32-bdfb-a0cfd10bf34c.png">

Raw text: `{"fingerprint":"fingerprint","shortName":"id","category":"CATEGORY1","lcStatus":"STATUS1","useInstead":"useInstead","traceRefs":[],"longName":"longName","content":"content","commit":{"id":1,"commitHash":"hash","commitMessage":"message","commitTime":"2022-11-17T08:38:17.193018","commitAuthor":"author"},"version":5}`.

4. The terminal output of your IDE should look like this: 
<img width="877" alt="image" src="https://user-images.githubusercontent.com/58821481/202390314-918956c0-e9c1-4b78-988d-22e6faf6ace5.png">
