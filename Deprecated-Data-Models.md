# Problem

The document, which includes git meta data and all committed changes regarding different SpecItems, points to the initial version of the specItem. Even if we add new tags to a SpecItem the document still points to the initial version of the SpecItem. In the screenshot below, you can see in the table `spec_item` that 2 versions of SpecItem with the ID `ID1` exist. It is obvious that `2023-01-18 20:34:34.128329` happened before `2023-01-18 20:34:34.206327` (i.e. we added some tags to the previous version, this explains the time difference and the creation of a new version). If we try to delete the SpecItem directly in the `spec_item` table, it will raise an exception because the primary key for the SpecItem is used a foreign key in another (i.e. `document_entity_spec_items`).

## Expected behaviour

Latest version of a SpecItem is deleted.

## Actual behaviour

Initial version of a SpecItem is deleted.

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/58821481/213282232-42f6342b-eb6f-427b-a5d0-35bce4fb6646.png">


## Exemplary deletion

After we delete the SpecItem with the ID `ID1` the inital version of the SpecItem is deleted. The latest version is still in the database.

**Note**: Timestamps differ from the screenshot above.

<img width="1001" alt="image" src="https://user-images.githubusercontent.com/58821481/213286118-16745020-8a0e-476b-8a94-aaeeced0d758.png">
