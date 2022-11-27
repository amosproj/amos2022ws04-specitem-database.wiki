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

### Idea
Extend the `SpecItem` class with the commit's time information:
```
@Entity
public class SpecItem {

    private String fingerprint;
    @Id
    private String shortName;

    @Column(name = "timestamp")
    private Timestamp timestamp; // We will need a conversion mechanism from the LDT to the TS

    // ...
}
```

### Example

Let's say that the following file is uploaded. The file's structure is simplified for this example, and the commit date is represented as `int`.

```
CommitHash: 6a066aaf-e2d1-
CommitDate: 1234
CommitMsg: abc

ShortName: SpecItem_0
// ...
Content: Content1

ShortName: SpecItem_1
// ...
Content: Content2
```

Processing the content of this file results in the following entities:

| ID         | timestamp | content  |
|------------|-----------|----------|
| SpecItem_0 | 1234      | content1 |
| SpecItem_1 | 1234      | content2 |

Now, another file comes in:

```
CommitHash: 6a066aaf-e2d1-
CommitDate: 2345
CommitMsg: abc

ShortName: SpecItem_0
// ...
Content: Content123

ShortName: SpecItem_2
// ...
Content: Content456
```

After the file has been processed, the table in the DB has the following form:

| ID         | timestamp | content    |
|------------|-----------|------------|
| SpecItem_0 | 1234      | content1   |
| SpecItem_1 | 1234      | content2   |
| SpecItem_0 | 2345      | content123 |
| SpecItem_2 | 2345      | content456 |

### Discussion

**How to get the current version or X last versions of the given spec item?**

`SELECT * FROM specitems WHERE ID=0 ORDER BY timestamp LIMIT X` // where X is the number of desired version, `1` for the latest.

**What are the advantages of this approach?**

- no need to check whether the item already exists
- no versioning problem in case of the item removal, i.e., version 1, 2, 4 when 3 was deleted
- simple
- no need to introduce extra data structures
- no need to preserve the state

**What are the possible disadvantages of this approach?**

The table might bloat quickly. Depending on the pace of updates and the total number of spec items, it might be worth considering splitting the table into two separate tables: one for the latest versions and the second for revisions.

**What changes are needed?**

Currently, the `shortName` is the primary key of a `SpecItem`. For this approach to work correctly, the primary key has to be transformed into a composite key, i.e., each spec item will be identified by the pair `(SpecItemId, Timestamp)`. Another idea is to have the `fingerprint` as the ID or introduce a new field for this purpose.

## Thai

## Georgi

## Tobias

## Kubi

# Discussion