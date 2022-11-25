# Current implementation

# Suggestions

## Kevin

That's why I would suggest that we should introduce a new object called `TraceRef` which contains the ID of a SpecItem and the version number of the SpecItem the current SpecItem is referring to.

```
TraceRef object:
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

# Problems