# Current implementation

Our current implementation of a SpecItem looks like this:
```
SpecItem class:
- shortName (a.k.a ID/primary key)
- ...
- version
- traceRefs
- ...
- content
```
- `shortName`: our primary key (NOT NULL).
- `version`: a number which is set manually.
- `traceRefs`: an attribute containing the IDs of other SpecItems the current SpecItem is referring to.
- `content`: contains the "real" information (NOT NULL)

# Suggestions

## Kevin

In order to handle different versions of a SpecItem, I would like to introduce a new attribute `oldVersions` for the SpecItem class.
```
SpecItem class:
- shortName
- ...
- oldVersions: [OldSpecItemVersion1, OldSpecItemVersion2,...]
- content
```
As you can see, the attribute `oldVersions` is a list of older versions of the same SpecItem. Here, `OldSpecItemVersion1` could be _either a new class or just a string_ (SpecItem object as a string). The version number can be easily incremented by checking the db if an existing entry with the same ID (shortName) is already stored.

That's why I would suggest that we should introduce a new class called `TraceRef` which contains the ID of a SpecItem and the version number of the SpecItem the current SpecItem is referring to.

```
TraceRef class:
- ID (shortName) of a SpecItem
- Version number of a SpecItem
```

The advantage of this approach would be that the current SpecItem always refers to the origin version of the target SpecItem.
*Note*: If the version number of the target SpecItem is not stored, the current SpecItem refers to the latest version of the target SpecItem (in case a link to a SpecItem always refers to the latest version) but it might happen that the content of the latest version and the original version of the target SpecItem are completely different.

## Dawid

## Thai

## Georgi

## Tobias

## Kubi

# Discussion